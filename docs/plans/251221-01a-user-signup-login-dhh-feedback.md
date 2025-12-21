# DHH Code Review: User Signup and Login Spec

**Reviewed:** 251221-01a-user-signup-login.md
**Date:** 2025-12-21

---

## Overall Assessment

This is a solid spec that demonstrates good understanding of multi-tenant SaaS architecture. The core design is sound: Identity/User separation, magic link authentication, the Account model with external IDs for URL slugging, the middleware approach for tenant extraction. These are proven patterns, and the spec faithfully adapts them.

However, the spec commits several sins against Rails elegance. There is unnecessary complexity in the session expiry mechanism, redundant controller logic, and some code that simply does not read well. The sliding session expiry with database-backed activity tracking is over-engineered for the stated requirement. Some model methods are clunky. The views have inline Tailwind class sprawl that will become unmaintainable.

This spec would not be merged into Rails core in its current form. It needs refinement.

---

## Critical Issues

### 1. Over-Engineered Session Expiry

The spec introduces `last_active_at`, `touch_activity`, `find_valid_session`, `extend_session_cookie`, and an hourly throttle for activity updates. This is classic over-engineering.

**The stated requirement:** "Sessions expire after 30 days of inactivity."

**The simpler solution:** Use the existing `updated_at` column. Touch the session on activity. Let the cookie expiry handle the rest.

```ruby
# Current spec - too much machinery
class Session < ApplicationRecord
  SESSION_EXPIRY = 30.days

  scope :active, -> { where(last_active_at: SESSION_EXPIRY.ago..) }
  scope :expired, -> { where(last_active_at: ..SESSION_EXPIRY.ago) }

  before_create :set_last_active_at

  def expired?
    last_active_at < SESSION_EXPIRY.ago
  end

  def touch_activity
    update_column(:last_active_at, Time.current) if last_active_at < 1.hour.ago
  end
  # ...
end
```

```ruby
# Better - simpler, leverages Rails conventions
class Session < ApplicationRecord
  EXPIRY = 30.days

  scope :active, -> { where("updated_at > ?", EXPIRY.ago) }

  def expired?
    updated_at < EXPIRY.ago
  end

  def touch_if_stale
    touch if updated_at < 1.hour.ago
  end
end
```

The `last_active_at` column is redundant. `updated_at` already captures when the record was last modified. Use it.

### 2. The Authentication Concern Has Too Many Responsibilities

The `Authentication` concern handles:
- Session validation
- Session creation
- Cookie management
- Activity tracking
- Redirect logic
- Account scoping

This violates the Single Responsibility Principle that concerns are meant to uphold. The concern should handle authentication state. Cookie management and session lifecycle are separate concerns.

**Split into:**
- `Authentication` - core auth logic, `authenticated?`, `require_authentication`
- `SessionManagement` - cookie handling, session creation, termination

### 3. Rescue-All in Signup#complete

```ruby
def complete
  return false unless valid?(:completion)

  @account = Account.create_with_owner(...)
  @user = @account.users.find_by!(role: :owner)
  true
rescue => e  # <-- This is a code smell
  errors.add(:base, "Account creation failed")
  Rails.error.report(e)
  false
end
```

Catching all exceptions masks bugs. If there is a typo in the code, you will get "Account creation failed" instead of a stack trace. Be specific:

```ruby
rescue ActiveRecord::RecordInvalid, ActiveRecord::RecordNotUnique => e
  errors.add(:base, e.message)
  false
end
```

---

## Improvements Needed

### 4. The MagicLink Enum Declaration Is Non-Idiomatic

```ruby
# Current
enum :purpose, { sign_in: 0, sign_up: 1 }, prefix: :for, default: :sign_in
```

The base spec uses the cleaner array form:

```ruby
# Better - matches Rails conventions
enum :purpose, %w[sign_in sign_up], prefix: :for, default: :sign_in
```

Rails will handle the integer mapping. The explicit hash adds visual noise without benefit.

### 5. User Role Enum Inconsistency

```ruby
# In the spec
enum :role, { owner: "owner", admin: "admin", member: "member", system: "system" }
```

This stores strings in the database. The base spec uses symbols with `.index_by(&:itself)`:

```ruby
# Base spec - stores integers, more efficient
enum :role, %i[owner admin member system].index_by(&:itself)
```

Pick one approach and be consistent. String storage is fine for human-readable databases, but document the choice.

### 6. Account.accepting_signups? Should Be a Class Method, Not a Class Attribute

```ruby
# Current
class << self
  attr_accessor :multi_tenant
end
self.multi_tenant = true

def self.accepting_signups?
  multi_tenant || none?
end
```

This is awkward. The `multi_tenant` class attribute is set globally but checked per-request. Use Rails configuration instead:

```ruby
# Better - use Rails.configuration
def self.accepting_signups?
  Rails.configuration.fuzzy_kit.multi_tenant || none?
end

# Or environment-based
def self.accepting_signups?
  !Rails.env.production? || ENV["ALLOW_SIGNUPS"] == "true" || none?
end
```

The current approach works, but it feels like configuration hiding in code.

### 7. Current#identity= Has Subtle Ordering Dependencies

```ruby
def identity=(value)
  super
  self.user = value&.users&.find_by(account: account) if value.present?
end
```

This only works if `account` is set before `identity`. The Current class should document this or enforce it:

```ruby
def session=(value)
  super
  self.identity = value&.identity
  # Note: user is derived from identity + account
  # Setting session without account means user will be nil
  derive_user_from_identity_and_account
end

private

def derive_user_from_identity_and_account
  self.user = identity&.users&.find_by(account: account)
end
```

### 8. Duplicate Email Normalization

Email normalization happens in two places:

```ruby
# In Identity model
normalizes :email_address, with: ->(value) { value.strip.downcase.presence }

# In SessionsController#create
email = params[:email_address].to_s.strip.downcase
```

The controller should not duplicate what the model already does. Just pass the raw value:

```ruby
def create
  if identity = Identity.find_by(email_address: params[:email_address])
    # ...
  end
end
```

ActiveRecord's `normalizes` handles it.

### 9. The Signup Form Object Could Be Cleaner

```ruby
attr_accessor :email_address, :full_name, :account_name, :identity
attr_reader :account, :user
```

Mixing `attr_accessor` and `attr_reader` for different attributes is fine, but consider using `ActiveModel::Attributes` for type casting:

```ruby
class Signup
  include ActiveModel::Model
  include ActiveModel::Attributes

  attribute :email_address, :string
  attribute :full_name, :string
  attribute :account_name, :string
  attribute :identity

  # ...
end
```

This gives you `#attributes`, type coercion, and a cleaner API.

### 10. Sessions::MagicLinksController#handle_successful_verification Should Leverage the Model

```ruby
def verify_user_if_invited(identity)
  identity.users.pending_verification.find_each(&:verify)
end
```

This logic belongs on the Identity model:

```ruby
# app/models/identity.rb
def verify_pending_users
  users.pending_verification.find_each(&:verify)
end
```

Then the controller simply calls:

```ruby
def handle_successful_verification(magic_link)
  start_new_session_for(magic_link.identity)
  magic_link.identity.verify_pending_users
  redirect_to after_sign_in_url(magic_link)
end
```

Controllers should exercise the domain model, not implement domain logic.

### 11. View Class Sprawl

The views have Tailwind class lists that are 100+ characters long:

```erb
<%= form.submit "Continue with email",
      class: "w-full flex justify-center py-3 px-4 border border-transparent rounded-lg shadow-sm text-sm font-medium text-white bg-blue-600 hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500 cursor-pointer" %>
```

Extract these into component classes or use `@apply` in your CSS:

```css
/* app/assets/stylesheets/components/buttons.css */
.btn-primary {
  @apply w-full flex justify-center py-3 px-4 border border-transparent rounded-lg shadow-sm text-sm font-medium text-white bg-blue-600 hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500 cursor-pointer;
}
```

```erb
<%= form.submit "Continue with email", class: "btn-primary" %>
```

The current approach will become unmaintainable as the application grows.

### 12. The Shake Controller Uses a Non-Standard Flash Pattern

```ruby
redirect_to session_magic_link_path, flash: { shake: true }
```

And then in the view:

```javascript
if (this.hasFormTarget && document.querySelector("[data-shake]")) {
  this.shake()
}
```

But there is no `data-shake` attribute anywhere. The flash and the Stimulus controller are disconnected. This needs to be wired together properly:

```erb
<div data-controller="shake" <%= "data-shake" if flash[:shake] %>>
```

Or use Turbo Streams to trigger the animation directly.

### 13. Missing before_action Guard in Signups::CompletionsController

The base spec has this controller without the `ensure_needs_completion` guard. This spec adds it, which is good:

```ruby
before_action :ensure_needs_completion
```

But the implementation redirects to `session_menu_path` which may not be the right destination if the user is not authenticated:

```ruby
def ensure_needs_completion
  redirect_to session_menu_path unless Current.identity&.accounts&.none?
end
```

If `Current.identity` is nil, this redirects to the menu, but the menu requires authentication. Add a check:

```ruby
def ensure_needs_completion
  return redirect_to new_session_path unless Current.identity
  redirect_to session_menu_path if Current.identity.accounts.any?
end
```

---

## What Works Well

### Clean Multi-Tenant Architecture

The Identity/User/Account separation is correct. One email (Identity) can belong to multiple workspaces (Accounts) via User records. This is the right model for multi-tenant SaaS.

### Magic Link Implementation

The MagicLink model is well-designed:
- Short codes that are easy to type
- Typo-tolerant sanitization (O to 0, I to 1)
- Single-use with `consume` pattern
- Cleanup job for stale links

### RESTful Resource Design

The routes model actions as resources:
- `resource :session` for login/logout
- `resource :magic_link` for verification codes
- `resource :signup` with nested `:completion`

This follows Rails conventions properly.

### Middleware-Based Tenant Extraction

The `AccountSlug::Extractor` middleware is clean. Extracting the tenant from the URL path and modifying `script_name` and `path_info` is the right approach. URL helpers automatically include the prefix.

### Rate Limiting

Built-in Rails rate limiting on login and verification endpoints. Simple, effective.

### Sliding Session with Cookie Sync

The concept of extending both the database session and the cookie expiry together is sound. The implementation is over-complicated (see above), but the idea is right.

---

## Refactored Snippets

### Session Model (Simplified)

```ruby
class Session < ApplicationRecord
  EXPIRY = 30.days

  belongs_to :identity

  scope :active, -> { where("updated_at > ?", EXPIRY.ago) }
  scope :expired, -> { where("updated_at <= ?", EXPIRY.ago) }

  def expired?
    updated_at <= EXPIRY.ago
  end

  def refresh
    touch if stale?
  end

  def stale?
    updated_at < 1.hour.ago
  end

  def self.cleanup
    expired.delete_all
  end
end
```

No extra column. Uses `updated_at`. Reads naturally.

### Authentication Concern (Cleaned)

```ruby
module Authentication
  extend ActiveSupport::Concern

  included do
    before_action :require_account
    before_action :require_authentication
    helper_method :authenticated?
  end

  class_methods do
    def allow_unauthenticated_access(**options)
      skip_before_action :require_authentication, **options
      before_action :resume_session, **options
    end

    def require_unauthenticated_access(**options)
      allow_unauthenticated_access(**options)
      before_action :redirect_authenticated_user, **options
    end

    def disallow_account_scope(**options)
      skip_before_action :require_account, **options
    end
  end

  private

  def authenticated?
    Current.identity.present?
  end

  def require_account
    redirect_to session_menu_path(script_name: nil) unless Current.account
  end

  def require_authentication
    resume_session || request_authentication
  end

  def resume_session
    return unless (session = find_session_from_cookie)
    return if session.expired?

    session.refresh
    Current.session = session
    refresh_session_cookie(session)
  end

  def find_session_from_cookie
    Session.find_by_signed_id(cookies.signed[:session_token])
  end

  def request_authentication
    session[:return_to_after_authenticating] = request.url if Current.account
    redirect_to new_session_path(script_name: nil)
  end

  def after_authentication_url
    session.delete(:return_to_after_authenticating) || root_path
  end

  def redirect_authenticated_user
    redirect_to root_path if authenticated?
  end

  def start_new_session_for(identity)
    Session.create!(
      identity: identity,
      user_agent: request.user_agent,
      ip_address: request.remote_ip
    ).tap do |sess|
      Current.session = sess
      set_session_cookie(sess)
    end
  end

  def set_session_cookie(session)
    cookies.signed[:session_token] = {
      value: session.signed_id,
      httponly: true,
      same_site: :lax,
      expires: Session::EXPIRY.from_now
    }
  end

  def refresh_session_cookie(session)
    set_session_cookie(session)
  end

  def terminate_session
    Current.session&.destroy
    cookies.delete(:session_token)
  end
end
```

Cleaner naming. `find_session_from_cookie` instead of `find_valid_session` (validity is checked separately). `refresh` instead of `touch_activity`. Methods do one thing.

### Identity Model (With verify_pending_users)

```ruby
class Identity < ApplicationRecord
  has_many :sessions, dependent: :destroy
  has_many :magic_links, dependent: :destroy
  has_many :users, dependent: :nullify
  has_many :accounts, through: :users

  validates :email_address, presence: true,
    format: { with: URI::MailTo::EMAIL_REGEXP },
    uniqueness: { case_sensitive: false }

  normalizes :email_address, with: ->(value) { value.strip.downcase.presence }

  def send_magic_link(purpose: :sign_in)
    magic_links.create!(purpose: purpose).tap do |magic_link|
      MagicLinkMailer.verification_code(magic_link).deliver_later
    end
  end

  def join(account, **attributes)
    attributes[:name] ||= email_address
    account.users.find_or_create_by!(identity: self) do |user|
      user.assign_attributes(attributes)
    end
  end

  def verify_pending_users
    users.pending_verification.find_each(&:verify)
  end
end
```

Domain logic on the model where it belongs.

---

## Summary of Required Changes

1. **Remove `last_active_at` column** - Use `updated_at` instead
2. **Simplify Session model** - Remove redundant expiry machinery
3. **Fix the rescue-all** in Signup#complete - Be specific about exceptions
4. **Move `verify_user_if_invited`** to Identity model as `verify_pending_users`
5. **Remove duplicate email normalization** from SessionsController
6. **Fix the shake flash/Stimulus disconnect** - Wire them together properly
7. **Extract Tailwind classes** into component styles
8. **Fix `ensure_needs_completion`** to handle unauthenticated case
9. **Consider splitting Authentication concern** if it grows further
10. **Standardize enum declarations** - Pick array or hash form, be consistent

---

## Final Verdict

The architecture is sound. The implementation needs polish. With the changes above, this spec would meet the bar for Rails-worthy code. Without them, it has rough edges that will accumulate technical debt.

The multi-tenant foundation is exactly right. Do not simplify that away. But do simplify the session expiry mechanism and clean up the code that does not read well.

This is close. One more iteration will get it there.
