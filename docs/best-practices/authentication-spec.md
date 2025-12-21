# Authentication System Implementation Specification

This document provides a complete specification for implementing passwordless magic link authentication with multi-tenant account support. It includes exact class names, database schemas, and implementation details.

## Database Schema

### identities
Global user records tied to email addresses.

```ruby
create_table "identities", id: :uuid do |t|
  t.string "email_address", null: false
  t.boolean "staff", default: false, null: false
  t.timestamps
  t.index ["email_address"], unique: true
end
```

### sessions
Database-backed sessions for explicit revocation and tracking.

```ruby
create_table "sessions", id: :uuid do |t|
  t.references :identity, type: :uuid, null: false
  t.string "ip_address"
  t.string "user_agent", limit: 4096
  t.timestamps
end
```

### magic_links
Short-lived verification codes for passwordless auth.

```ruby
create_table "magic_links", id: :uuid do |t|
  t.references :identity, type: :uuid
  t.string "code", null: false
  t.datetime "expires_at", null: false
  t.integer "purpose", null: false  # enum: sign_in, sign_up
  t.timestamps
  t.index ["code"], unique: true
  t.index ["expires_at"]
end
```

### users
Per-account membership records.

```ruby
create_table "users", id: :uuid do |t|
  t.references :account, type: :uuid, null: false
  t.references :identity, type: :uuid  # nullable for deactivated users
  t.string "name", null: false
  t.string "role", default: "member", null: false  # owner, admin, member, system
  t.boolean "active", default: true, null: false
  t.datetime "verified_at"
  t.timestamps
  t.index ["account_id", "identity_id"], unique: true
end
```

### accounts
Tenant records with external IDs for URLs.

```ruby
create_table "accounts", id: :uuid do |t|
  t.bigint "external_account_id"  # 7+ digit number for URLs
  t.string "name", null: false
  t.timestamps
  t.index ["external_account_id"], unique: true
end
```

### identity_access_tokens (optional, for API auth)

```ruby
create_table "identity_access_tokens", id: :uuid do |t|
  t.references :identity, type: :uuid, null: false
  t.string "token"  # auto-generated via has_secure_token
  t.string "permission"  # read, write
  t.text "description"
  t.timestamps
end
```

## Models

### Current (CurrentAttributes)

Request-scoped state container.

```ruby
class Current < ActiveSupport::CurrentAttributes
  attribute :session, :user, :identity, :account

  def session=(value)
    super
    self.identity = value&.identity
  end

  def identity=(value)
    super
    self.user = value&.users&.find_by(account: account) if value.present?
  end

  def with_account(value, &)
    with(account: value, &)
  end

  def without_account(&)
    with(account: nil, &)
  end
end
```

### Identity

Global user tied to email.

```ruby
class Identity < ApplicationRecord
  has_many :sessions, dependent: :destroy
  has_many :magic_links, dependent: :destroy
  has_many :users, dependent: :nullify
  has_many :accounts, through: :users
  has_many :access_tokens, class_name: "Identity::AccessToken", dependent: :destroy

  validates :email_address, presence: true,
    format: { with: URI::MailTo::EMAIL_REGEXP },
    uniqueness: { case_sensitive: false }

  normalizes :email_address, with: ->(value) { value.strip.downcase.presence }

  def send_magic_link(purpose: :sign_in)
    magic_links.create!(purpose: purpose).tap do |magic_link|
      MagicLinkMailer.sign_in_instructions(magic_link).deliver_later
    end
  end

  def join(account, **attributes)
    attributes[:name] ||= email_address
    account.users.find_or_create_by!(identity: self) do |user|
      user.assign_attributes(attributes)
    end
  end

  # For QR code session transfer
  def transfer_id
    signed_id(purpose: :transfer, expires_in: 4.hours)
  end

  def self.find_by_transfer_id(id)
    find_signed(id, purpose: :transfer)
  end
end
```

### Session

Database-backed session record.

```ruby
class Session < ApplicationRecord
  belongs_to :identity
end
```

### MagicLink

Verification code for passwordless auth.

```ruby
class MagicLink < ApplicationRecord
  CODE_LENGTH = 6
  EXPIRATION_TIME = 15.minutes

  belongs_to :identity

  enum :purpose, %w[sign_in sign_up], prefix: :for, default: :sign_in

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
      .gsub("O", "0").gsub("I", "1").gsub("L", "1")  # Common typos
      .gsub(/[^A-Z0-9]/, "")
  end
end
```

### User

Per-account membership.

```ruby
class User < ApplicationRecord
  belongs_to :account
  belongs_to :identity, optional: true  # nil when deactivated

  enum :role, %i[owner admin member system].index_by(&:itself)

  validates :name, presence: true

  scope :active, -> { where(active: true).where.not(role: :system) }

  def admin?
    owner? || role == "admin"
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
    (admin? && !other.owner?) || other == self
  end
end
```

### Account

Tenant record.

```ruby
class Account < ApplicationRecord
  has_many :users, dependent: :destroy

  validates :name, presence: true

  before_create :assign_external_account_id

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

### Signup

Form object for account creation.

```ruby
class Signup
  include ActiveModel::Model
  include ActiveModel::Attributes

  attr_accessor :email_address, :full_name, :identity
  attr_reader :account, :user

  validates :email_address, format: { with: URI::MailTo::EMAIL_REGEXP }, on: :identity_creation
  validates :full_name, :identity, presence: true, on: :completion

  def create_identity
    @identity = Identity.find_or_create_by!(email_address: email_address)
    @identity.send_magic_link(purpose: :sign_up)
  end

  def complete
    return false unless valid?(:completion)

    @account = Account.create_with_owner(
      account: { name: "#{full_name}'s Account" },
      owner: { name: full_name, identity: identity }
    )
    @user = @account.users.find_by!(role: :owner)
    true
  rescue => e
    errors.add(:base, "Account creation failed")
    Rails.error.report(e)
    false
  end
end
```

### Identity::AccessToken (for API auth)

```ruby
class Identity::AccessToken < ApplicationRecord
  belongs_to :identity

  has_secure_token
  enum :permission, %w[read write].index_by(&:itself), default: :read

  def allows?(http_method)
    http_method.in?(%w[GET HEAD]) || write?
  end
end
```

## Middleware

### AccountSlug::Extractor

Extracts account from URL path prefix.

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

## Controller Concerns

### Authentication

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
    redirect_to session_menu_path(script_name: nil) unless Current.account.present?
  end

  def require_authentication
    resume_session || request_authentication
  end

  def resume_session
    if session = Session.find_signed(cookies.signed[:session_token])
      Current.session = session
    end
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
    Session.create!(identity: identity, user_agent: request.user_agent, ip_address: request.remote_ip).tap do |session|
      Current.session = session
      cookies.signed.permanent[:session_token] = {
        value: session.signed_id,
        httponly: true,
        same_site: :lax
      }
    end
  end

  def terminate_session
    Current.session&.destroy
    cookies.delete(:session_token)
  end
end
```

### Authentication::ViaMagicLink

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

### Authorization

```ruby
# app/controllers/concerns/authorization.rb
module Authorization
  extend ActiveSupport::Concern

  included do
    before_action :ensure_can_access_account, if: -> { Current.account && authenticated? }
  end

  private

  def ensure_can_access_account
    unless Current.user&.active?
      redirect_to session_menu_path(script_name: nil)
    end
  end

  def ensure_admin
    head :forbidden unless Current.user&.admin?
  end
end
```

## Controllers

### SessionsController

```ruby
class SessionsController < ApplicationController
  include Authentication::ViaMagicLink

  disallow_account_scope
  require_unauthenticated_access except: :destroy
  rate_limit to: 10, within: 3.minutes, only: :create

  layout "public"

  def new
  end

  def create
    email = params[:email_address].to_s.strip.downcase

    if identity = Identity.find_by(email_address: email)
      redirect_to_magic_link_verification(identity.send_magic_link)
    elsif Account.accepting_signups?
      signup = Signup.new(email_address: email)
      if signup.valid?(:identity_creation)
        redirect_to_magic_link_verification(signup.create_identity)
      else
        redirect_to new_session_path, alert: "Invalid email"
      end
    else
      # Fake redirect to prevent email enumeration
      redirect_to session_magic_link_path(script_name: nil)
    end
  end

  def destroy
    terminate_session
    redirect_to new_session_path(script_name: nil)
  end
end
```

### Sessions::MagicLinksController

```ruby
class Sessions::MagicLinksController < ApplicationController
  include Authentication::ViaMagicLink

  disallow_account_scope
  require_unauthenticated_access
  rate_limit to: 10, within: 15.minutes, only: :create

  layout "public"

  before_action :ensure_pending_authentication

  def show
  end

  def create
    if magic_link = MagicLink.consume(params[:code])
      if ActiveSupport::SecurityUtils.secure_compare(
           email_address_pending_authentication.to_s,
           magic_link.identity.email_address
         )
        clear_pending_authentication
        start_new_session_for(magic_link.identity)
        redirect_to after_sign_in_url(magic_link)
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

  def after_sign_in_url(magic_link)
    magic_link.for_sign_up? ? new_signup_completion_path : after_authentication_url
  end
end
```

### Sessions::MenusController

Account selection after login.

```ruby
class Sessions::MenusController < ApplicationController
  disallow_account_scope
  layout "public"

  def show
    @accounts = Current.identity.accounts
    redirect_to root_url(script_name: @accounts.first.slug) if @accounts.one?
  end
end
```

### SignupsController

```ruby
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

### Signups::CompletionsController

```ruby
class Signups::CompletionsController < ApplicationController
  disallow_account_scope
  layout "public"

  def new
    @signup = Signup.new(identity: Current.identity)
  end

  def create
    @signup = Signup.new(
      identity: Current.identity,
      full_name: params.dig(:signup, :full_name)
    )

    if @signup.complete
      redirect_to root_url(script_name: @signup.account.slug)
    else
      render :new, status: :unprocessable_entity
    end
  end
end
```

## Routes

```ruby
# config/routes.rb
Rails.application.routes.draw do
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

  # All other routes are within account scope (handled by middleware)
  root "landings#show"
end
```

## Mailer

```ruby
class MagicLinkMailer < ApplicationMailer
  def sign_in_instructions(magic_link)
    @magic_link = magic_link
    @identity = magic_link.identity

    mail(
      to: @identity.email_address,
      subject: "Your verification code is #{@magic_link.code}"
    )
  end
end
```

## Recurring Jobs

```yaml
# config/recurring.yml
cleanup_magic_links:
  command: "MagicLink.cleanup"
  schedule: every 4 hours
```

## Authentication Flow Summary

### Sign In (existing user)
1. `GET /session/new` → email form
2. `POST /session` → creates MagicLink, sends email, redirects
3. `GET /session/magic_link` → code entry form
4. `POST /session/magic_link` → validates code, creates Session, sets cookie
5. Redirects to `/session/menu` or saved URL

### Sign Up (new user)
1. `GET /signup/new` → email form
2. `POST /signup` → creates Identity + MagicLink with `purpose: :sign_up`
3. Code verification same as sign in
4. `GET /signup/completion/new` → name form
5. `POST /signup/completion` → creates Account with owner User
6. Redirects to new account

### Session Resume
1. Request arrives with `session_token` cookie
2. `Session.find_signed` validates and loads session
3. `Current.session=` cascades to set `Current.identity`
4. `Current.identity=` finds User for current account

### Multi-Tenant Resolution
1. Request: `GET /1234567/boards`
2. Middleware extracts `1234567`, moves to `script_name`
3. Finds Account, sets `Current.account`
4. Rails sees path as `/boards`
5. URL helpers automatically include prefix

## Constants

| Name | Value | Purpose |
|------|-------|---------|
| `MagicLink::CODE_LENGTH` | 6 | Verification code length |
| `MagicLink::EXPIRATION_TIME` | 15.minutes | Code validity |
| Account ID pattern | 7+ digits | URL path prefix |
| Session rate limit | 10/3min | Prevent brute force |
| Magic link rate limit | 10/15min | Prevent code guessing |
