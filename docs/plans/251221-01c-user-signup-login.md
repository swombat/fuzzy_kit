# Implementation Specification: User Signup and Login

**Plan ID:** 251221-01c
**Feature:** Multi-tenant User Authentication System
**Status:** Final
**Previous:** 251221-01b (incorporated DHH second round feedback)

---

## Executive Summary

This specification implements a complete passwordless authentication system for FuzzyKit, a multi-tenant SaaS application. The system uses magic link email verification, separates Identity (global authentication) from User (per-account membership), and supports both signup (creating new accounts) and invite flows (joining existing accounts).

### Key Design Decisions

1. **Session expiry uses `updated_at`**: Instead of a separate `last_active_at` column, we leverage the built-in `updated_at` timestamp with `touch` for activity tracking.
2. **Signup completion collects account name**: The completion form collects both user name AND account name.
3. **Invite flow pre-creates User records**: When inviting, the User record is created immediately. The invited person simply verifies their email.
4. **Focused concerns**: Authentication logic is split into smaller, single-purpose concerns.
5. **Component CSS classes**: View styling uses extracted `@apply` classes in a single consolidated file.

### Changes from 251221-01b

| Issue | Resolution |
|-------|------------|
| **CRITICAL: User#admin? infinite recursion** | Renamed to `has_admin_privileges?` to avoid conflict with enum method |
| MagicLink enum redundant default | Removed `default: :sign_in` from enum (database is authoritative) |
| after_sign_in_url purpose check unnecessary | Removed purpose check, now only checks `identity.accounts.none?` |
| Authorization verified? check differs from base spec | Removed `verified?` check to align with base spec |
| Multiple component CSS files | Consolidated into single `components.css` |
| Current query ordering | Changed to `account.users.find_by(identity:)` for efficiency |

---

## Architecture Overview

```
Identity (global, email-based)
    |
    +-- Session (authentication state, 30-day sliding expiry via updated_at)
    +-- MagicLink (passwordless auth codes)

Account (tenant)
    |
    +-- User (membership: owner/admin/member/system)
           |
           +-- verified_at (email verified timestamp)
           +-- role (owner, admin, member, system)
```

### Request Flow

1. Request arrives: `GET /1234567/boards`
2. Middleware extracts account ID from path, sets `Current.account`
3. Authentication loads session from cookie, validates expiry, refreshes if stale
4. `Current.session` set, cascades to `Current.identity`
5. `Current.user` derived from identity + current account
6. Authorization checks user is active
7. Controller loads resources through user's accessible scope

---

## Database Migrations

### Migration 1: Create Identities

```ruby
# db/migrate/YYYYMMDDHHMMSS_create_identities.rb
class CreateIdentities < ActiveRecord::Migration[8.1]
  def change
    create_table :identities, id: :uuid do |t|
      t.string :email_address, null: false
      t.boolean :staff, default: false, null: false
      t.timestamps
      t.index :email_address, unique: true
    end
  end
end
```

- [ ] Create migration file
- [ ] Run migration

### Migration 2: Create Sessions

```ruby
# db/migrate/YYYYMMDDHHMMSS_create_sessions.rb
class CreateSessions < ActiveRecord::Migration[8.1]
  def change
    create_table :sessions, id: :uuid do |t|
      t.references :identity, type: :uuid, null: false, foreign_key: true
      t.string :ip_address
      t.string :user_agent, limit: 4096
      t.timestamps
    end
  end
end
```

**Note:** No `last_active_at` column. We use `updated_at` for session activity tracking.

- [ ] Create migration file
- [ ] Run migration

### Migration 3: Create Magic Links

```ruby
# db/migrate/YYYYMMDDHHMMSS_create_magic_links.rb
class CreateMagicLinks < ActiveRecord::Migration[8.1]
  def change
    create_table :magic_links, id: :uuid do |t|
      t.references :identity, type: :uuid, null: false, foreign_key: true
      t.string :code, null: false
      t.datetime :expires_at, null: false
      t.integer :purpose, null: false, default: 0
      t.timestamps
      t.index :code, unique: true
      t.index :expires_at
    end
  end
end
```

- [ ] Create migration file
- [ ] Run migration

### Migration 4: Create Accounts

```ruby
# db/migrate/YYYYMMDDHHMMSS_create_accounts.rb
class CreateAccounts < ActiveRecord::Migration[8.1]
  def change
    create_table :accounts, id: :uuid do |t|
      t.bigint :external_account_id
      t.string :name, null: false
      t.timestamps
      t.index :external_account_id, unique: true
    end
  end
end
```

- [ ] Create migration file
- [ ] Run migration

### Migration 5: Create Users

```ruby
# db/migrate/YYYYMMDDHHMMSS_create_users.rb
class CreateUsers < ActiveRecord::Migration[8.1]
  def change
    create_table :users, id: :uuid do |t|
      t.references :account, type: :uuid, null: false, foreign_key: true
      t.references :identity, type: :uuid, foreign_key: true
      t.string :name, null: false
      t.integer :role, default: 2, null: false
      t.boolean :active, default: true, null: false
      t.datetime :verified_at
      t.timestamps
      t.index [:account_id, :identity_id], unique: true, where: "identity_id IS NOT NULL"
    end
  end
end
```

**Note:** `role` is integer-backed enum. Default 2 = member. Conditional unique index allows multiple users with `identity_id: nil` (deactivated users).

- [ ] Create migration file
- [ ] Run migration

---

## Models

### Current (CurrentAttributes)

Request-scoped state container.

```ruby
# app/models/current.rb
class Current < ActiveSupport::CurrentAttributes
  attribute :session, :user, :identity, :account

  def session=(value)
    super
    self.identity = value&.identity
  end

  def identity=(value)
    super
    derive_user_from_identity_and_account
  end

  def account=(value)
    super
    derive_user_from_identity_and_account
  end

  def with_account(value, &)
    with(account: value, &)
  end

  def without_account(&)
    with(account: nil, &)
  end

  private

  def derive_user_from_identity_and_account
    self.user = account&.users&.find_by(identity: identity)
  end
end
```

**Note:** Query uses `account.users.find_by(identity:)` rather than `identity.users.find_by(account:)` because the account's users collection is typically smaller, and account is set first via middleware.

- [ ] Create `app/models/current.rb`

### Identity

Global user tied to email address.

```ruby
# app/models/identity.rb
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

- [ ] Create `app/models/identity.rb`

### Session

Database-backed session with sliding expiry using `updated_at`.

```ruby
# app/models/session.rb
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

- [ ] Create `app/models/session.rb`

### MagicLink

Short-lived verification codes for passwordless auth.

```ruby
# app/models/magic_link.rb
class MagicLink < ApplicationRecord
  CODE_LENGTH = 6
  EXPIRATION_TIME = 15.minutes

  belongs_to :identity

  enum :purpose, %w[sign_in sign_up], prefix: :for

  scope :active, -> { where(expires_at: Time.current..) }
  scope :stale, -> { where(expires_at: ..Time.current) }

  before_validation :generate_code, :set_expiration, on: :create
  validates :code, presence: true, uniqueness: true

  def self.consume(code)
    active.find_by(code: sanitize_code(code))&.consume
  end

  def self.cleanup
    stale.delete_all
  end

  def consume
    destroy
    self
  end

  private

  def generate_code
    self.code ||= loop do
      candidate = SecureRandom.base36(CODE_LENGTH).upcase
      break candidate unless self.class.exists?(code: candidate)
    end
  end

  def set_expiration
    self.expires_at ||= EXPIRATION_TIME.from_now
  end

  def self.sanitize_code(code)
    return nil if code.blank?
    code.to_s.upcase
      .gsub("O", "0").gsub("I", "1").gsub("L", "1")
      .gsub(/[^A-Z0-9]/, "")
  end
end
```

**Note:** No `default:` in enum declaration. The database migration sets the default (`default: 0`), which is the authoritative source.

- [ ] Create `app/models/magic_link.rb`

### Account

Tenant record.

```ruby
# app/models/account.rb
class Account < ApplicationRecord
  has_many :users, dependent: :destroy

  validates :name, presence: true

  before_create :assign_external_account_id

  def self.accepting_signups?
    Rails.configuration.fuzzy_kit.multi_tenant || none?
  end

  def self.create_with_owner(account:, owner:)
    create!(**account).tap do |acct|
      acct.users.create!(role: :system, name: "System")
      acct.users.create!(**owner.merge(role: :owner, verified_at: Time.current))
    end
  end

  def slug
    "/#{format('%07d', external_account_id)}"
  end

  def system_user
    users.find_by!(role: :system)
  end

  private

  def assign_external_account_id
    self.external_account_id ||= SecureRandom.random_number(10_000_000..99_999_999)
  end
end
```

- [ ] Create `app/models/account.rb`

### User

Per-account membership.

```ruby
# app/models/user.rb
class User < ApplicationRecord
  belongs_to :account
  belongs_to :identity, optional: true

  enum :role, %i[owner admin member system]

  validates :name, presence: true

  scope :active, -> { where(active: true).where.not(role: :system) }
  scope :pending_verification, -> { where(verified_at: nil).where.not(identity: nil) }

  def has_admin_privileges?
    owner? || admin?
  end

  def verified?
    verified_at.present?
  end

  def verify
    update!(verified_at: Time.current) unless verified?
  end

  def deactivate
    update!(active: false, identity: nil)
  end

  def can_change?(other)
    (has_admin_privileges? && !other.owner?) || other == self
  end
end
```

**Note:** `has_admin_privileges?` is used instead of overriding `admin?`. The enum provides `owner?` and `admin?` methods for checking the specific role. `has_admin_privileges?` answers "can this user do admin things?" which includes both owners and admins.

- [ ] Create `app/models/user.rb`

### Signup (Form Object)

Encapsulates the two-phase signup process.

```ruby
# app/models/signup.rb
class Signup
  include ActiveModel::Model
  include ActiveModel::Attributes

  attribute :email_address, :string
  attribute :full_name, :string
  attribute :account_name, :string
  attribute :identity

  attr_reader :account, :user

  validates :email_address, format: { with: URI::MailTo::EMAIL_REGEXP }, on: :identity_creation
  validates :full_name, :identity, presence: true, on: :completion
  validates :account_name, presence: true, on: :completion

  def create_identity
    @identity = Identity.find_or_create_by!(email_address: email_address)
    @identity.send_magic_link(purpose: :sign_up)
  end

  def complete
    return false unless valid?(:completion)

    @account = Account.create_with_owner(
      account: { name: account_name },
      owner: { name: full_name, identity: identity }
    )
    @user = @account.users.find_by!(role: :owner)
    true
  rescue ActiveRecord::RecordInvalid, ActiveRecord::RecordNotUnique => e
    errors.add(:base, e.message)
    false
  end

  def default_account_name
    "#{full_name}'s Account" if full_name.present?
  end
end
```

- [ ] Create `app/models/signup.rb`

---

## Configuration

### Multi-Tenant Configuration

```ruby
# config/initializers/fuzzy_kit.rb
Rails.configuration.fuzzy_kit = ActiveSupport::OrderedOptions.new
Rails.configuration.fuzzy_kit.multi_tenant = ENV.fetch("FUZZY_KIT_MULTI_TENANT", "true") == "true"
```

- [ ] Create `config/initializers/fuzzy_kit.rb`

---

## Middleware

### AccountSlug::Extractor

Extracts account from URL path prefix and sets `Current.account`.

```ruby
# config/initializers/account_slug.rb
module AccountSlug
  PATTERN = /\A\/(\d{7,})/

  class Extractor
    def initialize(app)
      @app = app
    end

    def call(env)
      request = ActionDispatch::Request.new(env)

      if request.path_info =~ PATTERN
        external_id = $1.to_i
        request.script_name = "/#{$1}"
        request.path_info = $'.empty? ? "/" : $'

        if account = Account.find_by(external_account_id: external_id)
          Current.with_account(account) { @app.call(env) }
        else
          @app.call(env)
        end
      else
        Current.without_account { @app.call(env) }
      end
    end
  end
end

Rails.application.config.middleware.insert_after Rack::TempfileReaper, AccountSlug::Extractor
```

- [ ] Create `config/initializers/account_slug.rb`

---

## Controller Concerns

### Authentication

Core authentication logic. Focused on authentication state only.

```ruby
# app/controllers/concerns/authentication.rb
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
end
```

- [ ] Create `app/controllers/concerns/authentication.rb`

### SessionManagement

Handles session lifecycle: creation, cookie management, termination.

```ruby
# app/controllers/concerns/session_management.rb
module SessionManagement
  extend ActiveSupport::Concern

  private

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

- [ ] Create `app/controllers/concerns/session_management.rb`

### Authentication::ViaMagicLink

Handles magic link verification flow.

```ruby
# app/controllers/concerns/authentication/via_magic_link.rb
module Authentication::ViaMagicLink
  extend ActiveSupport::Concern

  private

  def redirect_to_magic_link_verification(magic_link)
    set_pending_authentication(magic_link)
    show_dev_code(magic_link) if Rails.env.development?
    redirect_to session_magic_link_path(script_name: nil)
  end

  def set_pending_authentication(magic_link)
    cookies[:pending_authentication_token] = {
      value: pending_auth_verifier.generate(magic_link.identity.email_address, expires_at: magic_link.expires_at),
      httponly: true,
      same_site: :lax,
      expires: magic_link.expires_at
    }
  end

  def email_address_pending_authentication
    pending_auth_verifier.verified(cookies[:pending_authentication_token])
  end

  def clear_pending_authentication
    cookies.delete(:pending_authentication_token)
  end

  def pending_auth_verifier
    Rails.application.message_verifier(:pending_authentication)
  end

  def show_dev_code(magic_link)
    flash[:magic_link_code] = magic_link.code
  end
end
```

- [ ] Create `app/controllers/concerns/authentication/via_magic_link.rb`

### Authorization

Handles authorization checks.

```ruby
# app/controllers/concerns/authorization.rb
module Authorization
  extend ActiveSupport::Concern

  included do
    before_action :ensure_can_access_account, if: -> { Current.account && authenticated? }
  end

  private

  def ensure_can_access_account
    redirect_to session_menu_path(script_name: nil) unless Current.user&.active?
  end

  def ensure_admin
    head :forbidden unless Current.user&.has_admin_privileges?
  end
end
```

**Note:** Only checks `active?`, not `verified?`. This aligns with the base authentication spec. Unverified users can access the account but may have limited permissions enforced at the feature level.

- [ ] Create `app/controllers/concerns/authorization.rb`

---

## Controllers

### ApplicationController Updates

```ruby
# app/controllers/application_controller.rb
class ApplicationController < ActionController::Base
  include Authentication
  include SessionManagement
  include Authorization

  allow_browser versions: :modern
end
```

- [ ] Update `app/controllers/application_controller.rb`

### SessionsController

Handles login initiation.

```ruby
# app/controllers/sessions_controller.rb
class SessionsController < ApplicationController
  include Authentication::ViaMagicLink

  disallow_account_scope
  require_unauthenticated_access except: :destroy
  rate_limit to: 10, within: 3.minutes, only: :create

  layout "public"

  def new
  end

  def create
    if identity = Identity.find_by(email_address: params[:email_address])
      redirect_to_magic_link_verification(identity.send_magic_link)
    elsif Account.accepting_signups?
      signup = Signup.new(email_address: params[:email_address])
      if signup.valid?(:identity_creation)
        redirect_to_magic_link_verification(signup.create_identity)
      else
        redirect_to new_session_path, alert: "Invalid email address"
      end
    else
      redirect_to session_magic_link_path(script_name: nil)
    end
  end

  def destroy
    terminate_session
    redirect_to new_session_path(script_name: nil)
  end
end
```

**Note:** No manual email normalization. The Identity model's `normalizes` handles it via ActiveRecord query normalization.

- [ ] Create `app/controllers/sessions_controller.rb`

### Sessions::MagicLinksController

Handles magic link code verification.

```ruby
# app/controllers/sessions/magic_links_controller.rb
class Sessions::MagicLinksController < ApplicationController
  include Authentication::ViaMagicLink

  disallow_account_scope
  require_unauthenticated_access
  rate_limit to: 10, within: 15.minutes, only: :create

  layout "public"

  before_action :ensure_pending_authentication

  def show
    @shake = flash[:shake]
  end

  def create
    if magic_link = MagicLink.consume(params[:code])
      if ActiveSupport::SecurityUtils.secure_compare(
           email_address_pending_authentication.to_s,
           magic_link.identity.email_address
         )
        clear_pending_authentication
        handle_successful_verification(magic_link)
      else
        clear_pending_authentication
        redirect_to new_session_path, alert: "Something went wrong"
      end
    else
      redirect_to session_magic_link_path, flash: { shake: true }
    end
  end

  private

  def ensure_pending_authentication
    unless email_address_pending_authentication.present?
      redirect_to new_session_path, alert: "Enter your email to sign in"
    end
  end

  def handle_successful_verification(magic_link)
    start_new_session_for(magic_link.identity)
    magic_link.identity.verify_pending_users
    redirect_to after_sign_in_url(magic_link.identity)
  end

  def after_sign_in_url(identity)
    # New signup with no accounts -> complete signup
    # Invited user (has accounts) -> menu to select account
    # Returning user -> return to saved URL or root
    if identity.accounts.none?
      new_signup_completion_path
    else
      after_authentication_url
    end
  end
end
```

**Note:** `after_sign_in_url` no longer checks `magic_link.for_sign_up?`. If the identity has no accounts, they need to complete signup regardless of how they got here (signup form or login form with new email).

- [ ] Create `app/controllers/sessions/magic_links_controller.rb`

### Sessions::MenusController

Account selection after login.

```ruby
# app/controllers/sessions/menus_controller.rb
class Sessions::MenusController < ApplicationController
  disallow_account_scope
  layout "public"

  def show
    @accounts = Current.identity.accounts
    redirect_to root_url(script_name: @accounts.first.slug) if @accounts.one?
  end
end
```

- [ ] Create `app/controllers/sessions/menus_controller.rb`

### SignupsController

Handles new signup initiation.

```ruby
# app/controllers/signups_controller.rb
class SignupsController < ApplicationController
  include Authentication::ViaMagicLink

  disallow_account_scope
  allow_unauthenticated_access
  rate_limit to: 10, within: 3.minutes, only: :create

  layout "public"

  before_action :redirect_if_not_accepting_signups

  def new
    @signup = Signup.new
  end

  def create
    @signup = Signup.new(email_address: params.dig(:signup, :email_address))
    if @signup.valid?(:identity_creation)
      redirect_to_magic_link_verification(@signup.create_identity)
    else
      render :new, status: :unprocessable_entity
    end
  end

  private

  def redirect_if_not_accepting_signups
    redirect_to new_session_path unless Account.accepting_signups?
  end
end
```

- [ ] Create `app/controllers/signups_controller.rb`

### Signups::CompletionsController

Handles signup completion (name + account name).

```ruby
# app/controllers/signups/completions_controller.rb
class Signups::CompletionsController < ApplicationController
  disallow_account_scope
  layout "public"

  before_action :ensure_needs_completion

  def new
    @signup = Signup.new(identity: Current.identity)
  end

  def create
    @signup = Signup.new(
      identity: Current.identity,
      full_name: params.dig(:signup, :full_name),
      account_name: params.dig(:signup, :account_name)
    )

    if @signup.complete
      redirect_to root_url(script_name: @signup.account.slug)
    else
      render :new, status: :unprocessable_entity
    end
  end

  private

  def ensure_needs_completion
    return redirect_to new_session_path unless Current.identity
    redirect_to session_menu_path if Current.identity.accounts.any?
  end
end
```

- [ ] Create `app/controllers/signups/completions_controller.rb`

### HomeController Update

The existing home controller needs authentication.

```ruby
# app/controllers/home_controller.rb
class HomeController < ApplicationController
  def show
  end
end
```

- [ ] Update `app/controllers/home_controller.rb` if needed

---

## Routes

```ruby
# config/routes.rb
Rails.application.routes.draw do
  get "up" => "rails/health#show", as: :rails_health_check

  resource :session, only: [:new, :create, :destroy] do
    scope module: :sessions do
      resource :magic_link, only: [:show, :create]
      resource :menu, only: :show
    end
  end

  resource :signup, only: [:new, :create] do
    scope module: :signups do
      resource :completion, only: [:new, :create]
    end
  end

  root "home#show"
end
```

- [ ] Update `config/routes.rb`

---

## Views

### CSS Component Classes

Consolidated component classes in a single file for maintainability.

```css
/* app/assets/stylesheets/components.css */

/* Buttons */
.btn {
  @apply flex justify-center py-3 px-4 rounded-lg shadow-sm text-sm font-medium focus:outline-none focus:ring-2 focus:ring-offset-2 cursor-pointer transition-colors;
}

.btn-primary {
  @apply btn w-full border border-transparent text-white bg-blue-600 hover:bg-blue-700 focus:ring-blue-500;
}

.btn-secondary {
  @apply btn w-full border border-gray-300 text-gray-700 bg-white hover:bg-gray-50 focus:ring-blue-500;
}

/* Forms */
.form-label {
  @apply block text-sm font-medium text-gray-700 mb-2;
}

.form-input {
  @apply block w-full rounded-lg border-gray-300 shadow-sm focus:border-blue-500 focus:ring-blue-500;
}

.form-hint {
  @apply mt-1 text-sm text-gray-500;
}

.form-errors {
  @apply p-4 bg-red-50 border border-red-200 rounded-lg text-red-700 text-sm;
}

.form-errors ul {
  @apply list-disc list-inside;
}

/* Cards */
.card {
  @apply bg-white rounded-xl shadow-sm border border-gray-200 p-8;
}

.card-title {
  @apply text-2xl font-semibold text-gray-900 text-center;
}

.card-subtitle {
  @apply text-gray-600 text-center;
}

/* Alerts */
.alert {
  @apply mb-4 p-4 rounded-lg border;
}

.alert-error {
  @apply alert bg-red-50 border-red-200 text-red-700;
}

.alert-warning {
  @apply alert bg-yellow-50 border-yellow-200 text-yellow-800;
}

/* Animations */
@keyframes shake {
  0%, 100% { transform: translateX(0); }
  10%, 30%, 50%, 70%, 90% { transform: translateX(-4px); }
  20%, 40%, 60%, 80% { transform: translateX(4px); }
}

.animate-shake {
  animation: shake 0.5s ease-in-out;
}
```

- [ ] Create `app/assets/stylesheets/components.css`
- [ ] Import in `app/assets/stylesheets/application.css`

### Layouts

#### Public Layout

```erb
<%# app/views/layouts/public.html.erb %>
<!DOCTYPE html>
<html>
  <head>
    <title><%= content_for(:title) || "Fuzzy Kit" %></title>
    <meta name="viewport" content="width=device-width,initial-scale=1">
    <%= csrf_meta_tags %>
    <%= csp_meta_tag %>
    <%= stylesheet_link_tag :app, "data-turbo-track": "reload" %>
    <%= stylesheet_link_tag "tailwind", "data-turbo-track": "reload" %>
    <%= javascript_importmap_tags %>
  </head>

  <body class="bg-gray-50 min-h-screen flex items-center justify-center">
    <main class="w-full max-w-md px-6">
      <% if flash[:alert] %>
        <div class="alert-error"><%= flash[:alert] %></div>
      <% end %>
      <%= yield %>
    </main>
  </body>
</html>
```

- [ ] Create `app/views/layouts/public.html.erb`

### Session Views

#### sessions/new.html.erb

```erb
<%# app/views/sessions/new.html.erb %>
<% content_for(:title) { "Sign in - Fuzzy Kit" } %>

<div class="card">
  <h1 class="card-title mb-6">Sign in to Fuzzy Kit</h1>

  <%= form_with url: session_path, class: "space-y-6" do |form| %>
    <div>
      <%= form.label :email_address, "Email address", class: "form-label" %>
      <%= form.email_field :email_address,
            autofocus: true,
            autocomplete: "email",
            required: true,
            class: "form-input" %>
    </div>

    <%= form.submit "Continue with email", class: "btn-primary" %>
  <% end %>

  <% if Account.accepting_signups? %>
    <p class="mt-6 text-center text-sm text-gray-500">
      New to Fuzzy Kit?
      <%= link_to "Create an account", new_signup_path, class: "font-medium text-blue-600 hover:text-blue-500" %>
    </p>
  <% end %>
</div>
```

- [ ] Create `app/views/sessions/new.html.erb`

#### sessions/magic_links/show.html.erb

```erb
<%# app/views/sessions/magic_links/show.html.erb %>
<% content_for(:title) { "Enter verification code - Fuzzy Kit" } %>

<div class="card" data-controller="shake" data-shake-active-value="<%= @shake %>">
  <h1 class="card-title mb-2">Check your email</h1>
  <p class="card-subtitle mb-6">We sent a verification code to your email address.</p>

  <% if Rails.env.development? && flash[:magic_link_code] %>
    <div class="alert-warning text-center">
      Dev mode code: <strong><%= flash[:magic_link_code] %></strong>
    </div>
  <% end %>

  <%= form_with url: session_magic_link_path, class: "space-y-6", data: { shake_target: "form" } do |form| %>
    <div>
      <%= form.label :code, "Verification code", class: "form-label" %>
      <%= form.text_field :code,
            autofocus: true,
            autocomplete: "one-time-code",
            inputmode: "text",
            maxlength: 6,
            required: true,
            class: "form-input text-center text-2xl tracking-widest uppercase",
            style: "letter-spacing: 0.5em" %>
    </div>

    <%= form.submit "Verify", class: "btn-primary" %>
  <% end %>

  <p class="mt-6 text-center text-sm text-gray-500">
    Didn't receive it?
    <%= link_to "Try again", new_session_path, class: "font-medium text-blue-600 hover:text-blue-500" %>
  </p>
</div>
```

- [ ] Create `app/views/sessions/magic_links/show.html.erb`

#### sessions/menus/show.html.erb

```erb
<%# app/views/sessions/menus/show.html.erb %>
<% content_for(:title) { "Select account - Fuzzy Kit" } %>

<div class="card">
  <h1 class="card-title mb-6">Select an account</h1>

  <div class="space-y-3">
    <% @accounts.each do |account| %>
      <%= link_to root_url(script_name: account.slug),
            class: "block p-4 rounded-lg border border-gray-200 hover:border-blue-300 hover:bg-blue-50 transition-colors" do %>
        <div class="font-medium text-gray-900"><%= account.name %></div>
      <% end %>
    <% end %>
  </div>

  <% if Account.accepting_signups? %>
    <div class="mt-6 pt-6 border-t border-gray-200">
      <%= link_to "Create a new account", new_signup_completion_path, class: "btn-secondary" %>
    </div>
  <% end %>

  <p class="mt-6 text-center text-sm text-gray-500">
    <%= link_to "Sign out", session_path, data: { turbo_method: :delete }, class: "font-medium text-blue-600 hover:text-blue-500" %>
  </p>
</div>
```

- [ ] Create `app/views/sessions/menus/show.html.erb`

### Signup Views

#### signups/new.html.erb

```erb
<%# app/views/signups/new.html.erb %>
<% content_for(:title) { "Create account - Fuzzy Kit" } %>

<div class="card">
  <h1 class="card-title mb-6">Create your account</h1>

  <%= form_with model: @signup, url: signup_path, class: "space-y-6" do |form| %>
    <% if @signup.errors.any? %>
      <div class="form-errors">
        <ul>
          <% @signup.errors.full_messages.each do |message| %>
            <li><%= message %></li>
          <% end %>
        </ul>
      </div>
    <% end %>

    <div>
      <%= form.label :email_address, "Email address", class: "form-label" %>
      <%= form.email_field :email_address,
            autofocus: true,
            autocomplete: "email",
            required: true,
            class: "form-input" %>
    </div>

    <%= form.submit "Continue", class: "btn-primary" %>
  <% end %>

  <p class="mt-6 text-center text-sm text-gray-500">
    Already have an account?
    <%= link_to "Sign in", new_session_path, class: "font-medium text-blue-600 hover:text-blue-500" %>
  </p>
</div>
```

- [ ] Create `app/views/signups/new.html.erb`

#### signups/completions/new.html.erb

```erb
<%# app/views/signups/completions/new.html.erb %>
<% content_for(:title) { "Complete your signup - Fuzzy Kit" } %>

<div class="card">
  <h1 class="card-title mb-2">Almost there!</h1>
  <p class="card-subtitle mb-6">Just a few more details to get started.</p>

  <%= form_with model: @signup, url: signup_completion_path, class: "space-y-6", data: { controller: "signup-completion" } do |form| %>
    <% if @signup.errors.any? %>
      <div class="form-errors">
        <ul>
          <% @signup.errors.full_messages.each do |message| %>
            <li><%= message %></li>
          <% end %>
        </ul>
      </div>
    <% end %>

    <div>
      <%= form.label :full_name, "Your name", class: "form-label" %>
      <%= form.text_field :full_name,
            autofocus: true,
            autocomplete: "name",
            required: true,
            data: { signup_completion_target: "name", action: "input->signup-completion#updateAccountName" },
            class: "form-input" %>
    </div>

    <div>
      <%= form.label :account_name, "Account name", class: "form-label" %>
      <%= form.text_field :account_name,
            required: true,
            data: { signup_completion_target: "accountName" },
            class: "form-input" %>
      <p class="form-hint">This is the name of your workspace.</p>
    </div>

    <%= form.submit "Create account", class: "btn-primary" %>
  <% end %>
</div>
```

- [ ] Create `app/views/signups/completions/new.html.erb`

---

## Stimulus Controllers

### Signup Completion Controller

Auto-generates default account name from user name.

```javascript
// app/javascript/controllers/signup_completion_controller.js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static targets = ["name", "accountName"]

  connect() {
    this.accountNameModified = false
    this.accountNameTarget.addEventListener("input", () => {
      this.accountNameModified = true
    })
  }

  updateAccountName() {
    const name = this.nameTarget.value.trim()
    if (name && !this.accountNameModified) {
      this.accountNameTarget.value = `${name}'s Account`
    }
  }
}
```

- [ ] Create `app/javascript/controllers/signup_completion_controller.js`
- [ ] Register in `app/javascript/controllers/index.js`

### Shake Controller

Animates form on invalid code entry. Uses a Stimulus value to trigger.

```javascript
// app/javascript/controllers/shake_controller.js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static targets = ["form"]
  static values = { active: Boolean }

  connect() {
    if (this.activeValue && this.hasFormTarget) {
      this.shake()
    }
  }

  shake() {
    this.formTarget.classList.add("animate-shake")
    this.formTarget.addEventListener("animationend", () => {
      this.formTarget.classList.remove("animate-shake")
    }, { once: true })
  }
}
```

- [ ] Create `app/javascript/controllers/shake_controller.js`
- [ ] Register in `app/javascript/controllers/index.js`

---

## Mailer

### MagicLinkMailer

```ruby
# app/mailers/magic_link_mailer.rb
class MagicLinkMailer < ApplicationMailer
  def verification_code(magic_link)
    @magic_link = magic_link
    @identity = magic_link.identity

    mail(
      to: @identity.email_address,
      subject: "Your verification code is #{@magic_link.code}"
    )
  end
end
```

- [ ] Create `app/mailers/magic_link_mailer.rb`

### Mailer Views

#### magic_link_mailer/verification_code.html.erb

```erb
<%# app/views/magic_link_mailer/verification_code.html.erb %>
<!DOCTYPE html>
<html>
  <head>
    <meta content="text/html; charset=UTF-8" http-equiv="Content-Type" />
  </head>
  <body style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; line-height: 1.6; color: #333;">
    <div style="max-width: 600px; margin: 0 auto; padding: 40px 20px;">
      <h1 style="font-size: 24px; margin-bottom: 20px;">Your verification code</h1>

      <p style="margin-bottom: 20px;">Enter this code to sign in to Fuzzy Kit:</p>

      <div style="background: #f3f4f6; border-radius: 8px; padding: 20px; text-align: center; margin-bottom: 20px;">
        <span style="font-size: 32px; font-weight: bold; letter-spacing: 0.2em; font-family: monospace;">
          <%= @magic_link.code %>
        </span>
      </div>

      <p style="color: #666; font-size: 14px;">
        This code expires in 15 minutes. If you didn't request this code, you can safely ignore this email.
      </p>
    </div>
  </body>
</html>
```

- [ ] Create `app/views/magic_link_mailer/verification_code.html.erb`

#### magic_link_mailer/verification_code.text.erb

```erb
<%# app/views/magic_link_mailer/verification_code.text.erb %>
Your verification code

Enter this code to sign in to Fuzzy Kit:

<%= @magic_link.code %>

This code expires in 15 minutes. If you didn't request this code, you can safely ignore this email.
```

- [ ] Create `app/views/magic_link_mailer/verification_code.text.erb`

---

## Background Jobs

### Recurring Jobs Configuration

```yaml
# config/recurring.yml
cleanup_magic_links:
  command: "MagicLink.cleanup"
  schedule: every 4 hours

cleanup_sessions:
  command: "Session.cleanup"
  schedule: every day at 3am
```

- [ ] Create/update `config/recurring.yml`

---

## Testing Strategy

### Model Tests

```ruby
# test/models/identity_test.rb
class IdentityTest < ActiveSupport::TestCase
  test "normalizes email to lowercase" do
    identity = Identity.create!(email_address: "Test@Example.COM")
    assert_equal "test@example.com", identity.email_address
  end

  test "validates email format" do
    identity = Identity.new(email_address: "invalid")
    assert_not identity.valid?
    assert_includes identity.errors[:email_address], "is invalid"
  end

  test "sends magic link" do
    identity = identities(:one)
    assert_difference "MagicLink.count" do
      identity.send_magic_link
    end
  end

  test "verify_pending_users marks unverified users as verified" do
    identity = identities(:with_pending_user)
    user = identity.users.pending_verification.first
    assert_nil user.verified_at

    identity.verify_pending_users

    assert_not_nil user.reload.verified_at
  end
end
```

```ruby
# test/models/session_test.rb
class SessionTest < ActiveSupport::TestCase
  test "expired? returns true for sessions older than EXPIRY" do
    session = Session.new(updated_at: 31.days.ago)
    assert session.expired?
  end

  test "expired? returns false for recent sessions" do
    session = Session.new(updated_at: 1.day.ago)
    assert_not session.expired?
  end

  test "refresh touches the session when stale" do
    session = sessions(:stale)
    original_updated_at = session.updated_at

    session.refresh

    assert session.updated_at > original_updated_at
  end

  test "refresh does not touch fresh sessions" do
    session = sessions(:fresh)
    original_updated_at = session.updated_at

    session.refresh

    assert_equal original_updated_at, session.updated_at
  end

  test "cleanup deletes expired sessions" do
    assert_difference "Session.count", -1 do
      Session.cleanup
    end
  end
end
```

```ruby
# test/models/magic_link_test.rb
class MagicLinkTest < ActiveSupport::TestCase
  test "generates unique code on creation" do
    magic_link = MagicLink.create!(identity: identities(:one))
    assert_match(/\A[A-Z0-9]{6}\z/, magic_link.code)
  end

  test "sanitize_code handles common typos" do
    assert_equal "010101", MagicLink.send(:sanitize_code, "OILIOL")
  end

  test "consume returns and destroys the magic link" do
    magic_link = magic_links(:active)
    code = magic_link.code

    result = MagicLink.consume(code)

    assert_equal magic_link.id, result.id
    assert_raises(ActiveRecord::RecordNotFound) { magic_link.reload }
  end

  test "consume returns nil for invalid codes" do
    assert_nil MagicLink.consume("INVALID")
  end

  test "consume returns nil for expired codes" do
    assert_nil MagicLink.consume(magic_links(:expired).code)
  end
end
```

```ruby
# test/models/user_test.rb
class UserTest < ActiveSupport::TestCase
  test "has_admin_privileges? returns true for owners" do
    user = users(:owner)
    assert user.has_admin_privileges?
  end

  test "has_admin_privileges? returns true for admins" do
    user = users(:admin)
    assert user.has_admin_privileges?
  end

  test "has_admin_privileges? returns false for members" do
    user = users(:member)
    assert_not user.has_admin_privileges?
  end

  test "owner? returns true only for owners" do
    assert users(:owner).owner?
    assert_not users(:admin).owner?
    assert_not users(:member).owner?
  end

  test "admin? returns true only for admins" do
    assert_not users(:owner).admin?
    assert users(:admin).admin?
    assert_not users(:member).admin?
  end
end
```

- [ ] Create `test/models/identity_test.rb`
- [ ] Create `test/models/session_test.rb`
- [ ] Create `test/models/magic_link_test.rb`
- [ ] Create `test/models/account_test.rb`
- [ ] Create `test/models/user_test.rb`
- [ ] Create `test/models/signup_test.rb`

### Controller Tests

```ruby
# test/controllers/sessions_controller_test.rb
class SessionsControllerTest < ActionDispatch::IntegrationTest
  test "shows login form" do
    get new_session_path
    assert_response :success
  end

  test "creates magic link for existing identity" do
    identity = identities(:one)

    assert_difference "MagicLink.count" do
      post session_path, params: { email_address: identity.email_address }
    end

    assert_redirected_to session_magic_link_path
  end

  test "creates identity and magic link for new email when signups allowed" do
    assert_difference ["Identity.count", "MagicLink.count"] do
      post session_path, params: { email_address: "new@example.com" }
    end

    assert_redirected_to session_magic_link_path
  end

  test "normalizes email address" do
    identity = identities(:one)

    post session_path, params: { email_address: identity.email_address.upcase }

    assert_redirected_to session_magic_link_path
    assert_equal 1, Identity.where(email_address: identity.email_address).count
  end
end
```

- [ ] Create `test/controllers/sessions_controller_test.rb`
- [ ] Create `test/controllers/sessions/magic_links_controller_test.rb`
- [ ] Create `test/controllers/sessions/menus_controller_test.rb`
- [ ] Create `test/controllers/signups_controller_test.rb`
- [ ] Create `test/controllers/signups/completions_controller_test.rb`

### Integration Tests

```ruby
# test/integration/signup_flow_test.rb
class SignupFlowTest < ActionDispatch::IntegrationTest
  test "complete signup flow" do
    get new_signup_path
    assert_response :success

    post signup_path, params: { signup: { email_address: "new@example.com" } }
    assert_redirected_to session_magic_link_path

    magic_link = MagicLink.last

    post session_magic_link_path, params: { code: magic_link.code }
    assert_redirected_to new_signup_completion_path

    post signup_completion_path, params: {
      signup: { full_name: "Test User", account_name: "Test Account" }
    }

    account = Account.last
    assert_redirected_to root_url(script_name: account.slug)
    assert_equal "Test Account", account.name
    assert_equal "Test User", account.users.find_by(role: :owner).name
  end

  test "signup with typo in verification code" do
    post signup_path, params: { signup: { email_address: "new@example.com" } }
    magic_link = MagicLink.last
    typo_code = magic_link.code.gsub("0", "O")

    post session_magic_link_path, params: { code: typo_code }

    assert_redirected_to new_signup_completion_path
  end

  test "incomplete signup via login form still goes to completion" do
    post session_path, params: { email_address: "brand_new@example.com" }
    magic_link = MagicLink.last

    post session_magic_link_path, params: { code: magic_link.code }

    assert_redirected_to new_signup_completion_path
  end
end
```

```ruby
# test/integration/login_flow_test.rb
class LoginFlowTest < ActionDispatch::IntegrationTest
  test "login flow for existing user" do
    identity = identities(:with_account)
    account = identity.accounts.first

    get new_session_path
    post session_path, params: { email_address: identity.email_address }
    assert_redirected_to session_magic_link_path

    magic_link = MagicLink.last
    post session_magic_link_path, params: { code: magic_link.code }

    assert_redirected_to root_url(script_name: account.slug)
  end

  test "login shows account menu for multi-account user" do
    identity = identities(:with_multiple_accounts)

    post session_path, params: { email_address: identity.email_address }
    magic_link = MagicLink.last
    post session_magic_link_path, params: { code: magic_link.code }

    assert_redirected_to session_menu_path
  end
end
```

```ruby
# test/integration/session_expiry_test.rb
class SessionExpiryTest < ActionDispatch::IntegrationTest
  test "expired session requires re-authentication" do
    identity = identities(:with_account)
    account = identity.accounts.first
    session = Session.create!(identity: identity)
    session.update_column(:updated_at, 31.days.ago)

    get root_path(script_name: account.slug),
        headers: { "Cookie" => "session_token=#{session.signed_id}" }

    assert_redirected_to new_session_path
  end

  test "active session is refreshed" do
    identity = identities(:with_account)
    account = identity.accounts.first
    session = Session.create!(identity: identity)
    session.update_column(:updated_at, 2.hours.ago)

    get root_path(script_name: account.slug),
        headers: { "Cookie" => "session_token=#{session.signed_id}" }

    assert session.reload.updated_at > 2.hours.ago
  end
end
```

```ruby
# test/integration/invite_flow_test.rb
class InviteFlowTest < ActionDispatch::IntegrationTest
  test "invited user can sign in and access account" do
    identity = identities(:with_pending_user)
    account = accounts(:one)

    post session_path, params: { email_address: identity.email_address }
    magic_link = MagicLink.last

    post session_magic_link_path, params: { code: magic_link.code }

    user = identity.users.find_by(account: account)
    assert_not_nil user.reload.verified_at
    assert_redirected_to session_menu_path
  end
end
```

- [ ] Create `test/integration/signup_flow_test.rb`
- [ ] Create `test/integration/login_flow_test.rb`
- [ ] Create `test/integration/session_expiry_test.rb`
- [ ] Create `test/integration/invite_flow_test.rb`

### Fixtures

```yaml
# test/fixtures/identities.yml
one:
  email_address: user@example.com
  staff: false

staff:
  email_address: staff@example.com
  staff: true

with_account:
  email_address: member@example.com
  staff: false

with_multiple_accounts:
  email_address: multi@example.com
  staff: false

with_pending_user:
  email_address: pending@example.com
  staff: false
```

```yaml
# test/fixtures/sessions.yml
fresh:
  identity: one
  ip_address: "127.0.0.1"
  user_agent: "Test Agent"
  updated_at: <%= 30.minutes.ago %>

stale:
  identity: one
  ip_address: "127.0.0.1"
  user_agent: "Test Agent"
  updated_at: <%= 2.hours.ago %>

expired:
  identity: one
  ip_address: "127.0.0.1"
  user_agent: "Test Agent"
  updated_at: <%= 31.days.ago %>
```

```yaml
# test/fixtures/magic_links.yml
active:
  identity: one
  code: ABC123
  expires_at: <%= 10.minutes.from_now %>
  purpose: 0

expired:
  identity: one
  code: XYZ789
  expires_at: <%= 1.hour.ago %>
  purpose: 0
```

```yaml
# test/fixtures/accounts.yml
one:
  external_account_id: 12345678
  name: "Test Account"

two:
  external_account_id: 87654321
  name: "Second Account"
```

```yaml
# test/fixtures/users.yml
owner:
  account: one
  identity: with_account
  name: "Account Owner"
  role: 0
  verified_at: <%= 1.week.ago %>

admin:
  account: one
  identity: staff
  name: "Account Admin"
  role: 1
  verified_at: <%= 1.week.ago %>

member:
  account: one
  identity: one
  name: "Regular Member"
  role: 2
  verified_at: <%= 1.week.ago %>

pending:
  account: one
  identity: with_pending_user
  name: "Pending User"
  role: 2
  verified_at: ~

system:
  account: one
  identity: ~
  name: "System"
  role: 3
```

- [ ] Create `test/fixtures/identities.yml`
- [ ] Create `test/fixtures/sessions.yml`
- [ ] Create `test/fixtures/magic_links.yml`
- [ ] Create `test/fixtures/accounts.yml`
- [ ] Create `test/fixtures/users.yml`

---

## Implementation Checklist Summary

### Phase 1: Configuration
- [ ] Create fuzzy_kit configuration initializer

### Phase 2: Database Layer
- [ ] Create identities migration
- [ ] Create sessions migration
- [ ] Create magic_links migration
- [ ] Create accounts migration
- [ ] Create users migration
- [ ] Run all migrations

### Phase 3: Models
- [ ] Create Current model
- [ ] Create Identity model
- [ ] Create Session model
- [ ] Create MagicLink model
- [ ] Create Account model
- [ ] Create User model
- [ ] Create Signup form object

### Phase 4: Middleware
- [ ] Create AccountSlug::Extractor initializer

### Phase 5: Controller Layer
- [ ] Create Authentication concern
- [ ] Create SessionManagement concern
- [ ] Create Authentication::ViaMagicLink concern
- [ ] Create Authorization concern
- [ ] Update ApplicationController
- [ ] Create SessionsController
- [ ] Create Sessions::MagicLinksController
- [ ] Create Sessions::MenusController
- [ ] Create SignupsController
- [ ] Create Signups::CompletionsController

### Phase 6: Styling
- [ ] Create components.css (consolidated)
- [ ] Import components in application.css

### Phase 7: Views
- [ ] Create public layout
- [ ] Create sessions/new view
- [ ] Create sessions/magic_links/show view
- [ ] Create sessions/menus/show view
- [ ] Create signups/new view
- [ ] Create signups/completions/new view

### Phase 8: JavaScript
- [ ] Create signup_completion_controller.js
- [ ] Create shake_controller.js
- [ ] Register Stimulus controllers

### Phase 9: Mailer
- [ ] Create MagicLinkMailer
- [ ] Create verification_code email views

### Phase 10: Background Jobs
- [ ] Configure recurring.yml for cleanup jobs

### Phase 11: Routes
- [ ] Update config/routes.rb

### Phase 12: Testing
- [ ] Create fixtures
- [ ] Create model tests
- [ ] Create controller tests
- [ ] Create integration tests
- [ ] Run full test suite

---

## Edge Cases and Error Handling

### Session Expiry
- Sessions expire after 30 days of inactivity (checked via `updated_at`)
- Activity refreshes the session via `touch` (throttled to once per hour)
- Expired sessions are cleaned up by recurring job
- Cookie expiry is synchronized with session expiry

### Magic Link Security
- Codes expire after 15 minutes
- Single-use (deleted after consumption)
- Rate limited: 10 requests per 3 minutes for creation, 10 per 15 minutes for verification
- Common typos handled (O->0, I->1, L->1)
- Email must match pending authentication cookie

### Invite Flow
- User record created immediately by inviter with `verified_at: nil`
- When invited person verifies email, `verified_at` is set via `Identity#verify_pending_users`
- If identity already exists, uses existing identity
- If identity is new, creates identity on magic link verification
- Invited users go to account menu (they have accounts, so no completion needed)

### Multi-Account Users
- One identity can belong to multiple accounts
- After login, user sees account menu if they have multiple accounts
- Single account users are redirected directly to that account

### Account Creation
- External account ID is 7-8 digit random number
- Guaranteed unique via database constraint
- System user created automatically for each account
- Owner is marked verified immediately on account creation

### Signup Completion Guard
- Unauthenticated users are redirected to sign in
- Users with existing accounts are redirected to account menu
- Users without accounts (new signups) proceed to completion form

### Incomplete Signup Recovery
- If user starts signup but does not complete, and later tries to sign in
- The login form creates a new magic link
- After verification, `identity.accounts.none?` is true
- User is redirected to completion page regardless of magic link purpose

---

## Constants Reference

| Name | Value | Purpose |
|------|-------|---------|
| `Session::EXPIRY` | 30.days | Session inactivity timeout |
| `MagicLink::CODE_LENGTH` | 6 | Verification code length |
| `MagicLink::EXPIRATION_TIME` | 15.minutes | Code validity |
| Account ID pattern | 7+ digits | URL path prefix |
| Session rate limit | 10/3min | Prevent brute force |
| Magic link rate limit | 10/15min | Prevent code guessing |
| Session refresh throttle | 1 hour | Reduce database writes |

---

## Future Considerations

Items not included in this spec but may be needed later:

1. **API authentication** - `Identity::AccessToken` for API access
2. **QR code session transfer** - Transfer sessions between devices
3. **Remember device** - Trust specific devices for longer
4. **Audit logging** - Track authentication events
5. **Account deletion** - Self-service account removal
6. **User invitation UI** - Interface for inviting users (User records are created, but no UI yet)
