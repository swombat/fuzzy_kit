# Testing Philosophy for Agentic Development

## The Goal: Confidence Through Thoroughness

Tests exist to give you confidence about your system. With AI agents writing and maintaining tests, the calculus has changed. The old concern about "maintenance burden" matters less when an agent can update dozens of tests in minutes.

**Embrace thoroughness.** Write more tests, not fewer. Cover edge cases. Test error paths. The cost of comprehensive testing has dropped dramatically.

But thoroughness doesn't mean bloat. Heavy system tests that spin up browsers remain expensive in runtime. The goal is thorough *unit and integration* testing, not slow end-to-end suites.

## Prefer Integrated Tests

Test the real thing.

Don't test a mock. Don't test a stub. Don't test a carefully constructed test double that behaves almost like the real object except in the ways you've decided to fake.

**Exercise the full stack. Observe the system as a black box. Interact with it, observe outcomes.**

### What This Looks Like

In a Rails application, this means controller tests that exercise actual HTTP endpoints:

```ruby
class Cards::TriagesControllerTest < ActionController::TestCase
  include CardScoped

  test "triaging a card assigns it to a column" do
    card = cards(:inbox_card)
    column = columns(:doing)

    post :create, params: {
      account_id: @account.id,
      card_id: card.id,
      column_id: column.id
    }

    assert_equal column, card.reload.column
    assert_redirected_to card_path(card)
  end

  test "triaging creates an event" do
    card = cards(:inbox_card)
    column = columns(:doing)

    assert_difference -> { card.events.count }, +1 do
      post :create, params: {
        account_id: @account.id,
        card_id: card.id,
        column_id: column.id
      }
    end

    event = card.events.last
    assert_equal "triaged", event.action
    assert_equal column.name, event.particulars["column"]
  end

  test "triaging requires authentication" do
    sign_out
    card = cards(:inbox_card)

    post :create, params: {
      account_id: @account.id,
      card_id: card.id,
      column_id: columns(:doing).id
    }

    assert_redirected_to sign_in_path
  end

  test "triaging requires board access" do
    card = cards(:other_board_card)

    assert_raises(ActiveRecord::RecordNotFound) do
      post :create, params: {
        account_id: @account.id,
        card_id: card.id,
        column_id: columns(:doing).id
      }
    end
  end
end
```

Look at what we're checking:

- **Database modifications**: Did the card's column actually change?
- **Side effects**: Did we create the expected event?
- **HTTP responses**: Did we redirect correctly?
- **Authentication**: Is the endpoint protected?
- **Authorization**: Can users only access their own resources?

We're not stubbing `Card#triage_into`. We're calling the controller action, which hits the router, instantiates the controller, loads the card from the database, calls the domain method, commits the transaction, and returns a response.

That's confidence.

## Be Thorough

With agents maintaining tests, cover more ground:

### Test the Happy Path AND the Sad Paths

```ruby
class Card::PostponableTest < ActiveSupport::TestCase
  # Happy path
  test "postponing a card changes its status" do
    card = cards(:active_card)
    card.postpone
    assert card.postponed?
  end

  # Edge cases
  test "postponing an already postponed card is idempotent" do
    card = cards(:postponed_card)
    card.postpone
    assert card.postponed?
  end

  test "postponing clears the column" do
    card = cards(:triaged_card)
    card.postpone
    assert_nil card.reload.column
  end

  # Related behaviors
  test "postponing creates an event" do
    card = cards(:active_card)
    assert_difference -> { card.events.count }, +1 do
      card.postpone
    end
  end

  test "auto-postponing creates a different event type" do
    card = cards(:stale_card)
    card.auto_postpone
    assert_equal "auto_postponed", card.events.last.action
  end

  # Resuming
  test "resuming a postponed card makes it active" do
    card = cards(:postponed_card)
    card.resume
    assert card.active?
  end

  test "resuming resets the postponed_at timestamp" do
    card = cards(:postponed_card)
    card.resume
    assert_nil card.postponed_at
  end
end
```

### Test Error Conditions

```ruby
class Card::TriageableTest < ActiveSupport::TestCase
  test "cannot triage into a column from a different board" do
    card = cards(:inbox_card)
    other_board_column = columns(:other_board_doing)

    error = assert_raises(RuntimeError) do
      card.triage_into(other_board_column)
    end

    assert_match /must belong to the card board/, error.message
  end

  test "cannot triage a closed card" do
    card = cards(:closed_card)
    column = columns(:doing)

    assert_raises(Card::InvalidStateError) do
      card.triage_into(column)
    end
  end
end
```

### Test Authorization Boundaries

```ruby
class UsersControllerTest < ActionController::TestCase
  test "members cannot edit other users" do
    sign_in_as users(:member)
    other_user = users(:admin)

    patch :update, params: {
      account_id: @account.id,
      id: other_user.id,
      user: { name: "Hacked" }
    }

    assert_response :forbidden
    assert_equal "Admin User", other_user.reload.name
  end

  test "admins can edit non-owner users" do
    sign_in_as users(:admin)
    member = users(:member)

    patch :update, params: {
      account_id: @account.id,
      id: member.id,
      user: { name: "Updated Name" }
    }

    assert_redirected_to user_path(member)
    assert_equal "Updated Name", member.reload.name
  end

  test "admins cannot edit owners" do
    sign_in_as users(:admin)
    owner = users(:owner)

    patch :update, params: {
      account_id: @account.id,
      id: owner.id,
      user: { name: "Demoted" }
    }

    assert_response :forbidden
  end
end
```

## VCR for External Services

When interacting with external APIs, **use VCR instead of manual stubs**.

VCR records real HTTP interactions and replays them in tests. This gives you:

1. **Real responses**: You're testing against actual API behavior, not your assumptions
2. **Automatic updates**: Re-record cassettes when APIs change
3. **Less maintenance**: No need to manually craft stub responses
4. **Documentation**: Cassettes show exactly what the API returns

### Setup

```ruby
# test/support/vcr.rb
VCR.configure do |config|
  config.cassette_library_dir = "test/cassettes"
  config.hook_into :webmock
  config.ignore_localhost = true

  # Filter sensitive data
  config.filter_sensitive_data("<STRIPE_KEY>") { ENV["STRIPE_SECRET_KEY"] }
  config.filter_sensitive_data("<OPENAI_KEY>") { ENV["OPENAI_API_KEY"] }

  # Match on method and path, ignore query params order
  config.default_cassette_options = {
    match_requests_on: [:method, :path]
  }
end
```

### Usage

```ruby
class Webhook::DeliveryTest < ActiveSupport::TestCase
  test "delivers payload to endpoint" do
    VCR.use_cassette("webhook_delivery_success") do
      delivery = webhook_deliveries(:pending)
      delivery.deliver_now

      assert delivery.delivered?
      assert_equal 200, delivery.response_code
    end
  end

  test "handles endpoint timeout" do
    VCR.use_cassette("webhook_delivery_timeout") do
      delivery = webhook_deliveries(:to_slow_endpoint)
      delivery.deliver_now

      assert delivery.failed?
      assert_match /timeout/, delivery.error_message
    end
  end

  test "handles endpoint error response" do
    VCR.use_cassette("webhook_delivery_error") do
      delivery = webhook_deliveries(:to_broken_endpoint)
      delivery.deliver_now

      assert delivery.failed?
      assert_equal 500, delivery.response_code
    end
  end
end
```

### Recording Cassettes

First run records the cassette:

```bash
VCR_RECORD=new_episodes bin/rails test test/models/webhook/delivery_test.rb
```

Subsequent runs replay from the cassette. Re-record when the API changes:

```bash
rm test/cassettes/webhook_delivery_success.yml
VCR_RECORD=new_episodes bin/rails test test/models/webhook/delivery_test.rb
```

### When VCR Doesn't Fit

For APIs you control (like internal microservices), or for testing specific error conditions that are hard to reproduce, WebMock stubs are still appropriate:

```ruby
test "handles DNS resolution failure" do
  stub_request(:post, "https://webhook.example.com/endpoint")
    .to_raise(SocketError.new("getaddrinfo: Name or service not known"))

  delivery = webhook_deliveries(:pending)
  delivery.deliver_now

  assert delivery.failed?
  assert_match /DNS/, delivery.error_message
end
```

But prefer VCR for real external services.

## System Tests: Still a Tradeoff

System tests (Capybara + browser automation) have costs that agents can't eliminate:

- **Slow to run**: Spinning up browsers, rendering pages, waiting for JavaScript
- **Flaky**: Timing issues, animation waits, race conditions
- **Expensive in CI**: Browser instances consume significant resources

The thoroughness principle doesn't mean adding heavy system tests. It means comprehensive unit and integration tests that run fast.

Write system tests sparingly for critical user journeys where JavaScript behavior is essential to verify. For everything else, controller tests provide sufficient confidence.

## Fixtures Over Factories

**Fixtures are vastly superior to factories for most Rails applications.**

### The Speed Difference

Fixtures load once at suite start. Factories execute SQL inserts for every test. The difference is dramatic:

```
# With FactoryBot
Time: 00:03:24, Memory: 450 MB

# With fixtures
Time: 00:00:42, Memory: 180 MB
```

When agents run tests frequently during development, this speed matters even more.

### Fixtures as Realistic Data

Build fixtures that make sense as user data:

```yaml
# cards.yml
inbox_card:
  account: acme
  board: engineering
  title: "Fix login bug"
  description: "Users can't log in with magic links"
  status: active
  created_at: <%= 2.days.ago %>

triaged_card:
  account: acme
  board: engineering
  column: doing
  title: "Add dark mode"
  status: active
  created_at: <%= 1.week.ago %>

postponed_card:
  account: acme
  board: engineering
  title: "Refactor authentication"
  status: postponed
  postponed_at: <%= 3.days.ago %>
  created_at: <%= 2.weeks.ago %>

closed_card:
  account: acme
  board: engineering
  title: "Initial setup"
  status: closed
  closed_at: <%= 1.day.ago %>

stale_card:
  account: acme
  board: engineering
  title: "Old task"
  status: active
  last_active_at: <%= 45.days.ago %>
```

These fixtures tell a story. Each represents a real scenario you need to test.

### Fixtures as Development Seed Data

```bash
bin/rails db:fixtures:load
```

Your development database gets realistic data. Designers see representative content. Test data and development data stay in sync.

## What to Test Thoroughly

### Controller Tests

Every endpoint should have tests for:

- **Happy path**: Normal operation works
- **Authentication**: Unauthenticated requests are rejected
- **Authorization**: Users can only access their resources
- **Validation**: Invalid input is handled gracefully
- **Side effects**: Events, notifications, jobs are triggered

```ruby
class Cards::CommentsControllerTest < ActionController::TestCase
  test "creating a comment works" do
    card = cards(:active_card)

    assert_difference -> { card.comments.count }, +1 do
      post :create, params: {
        account_id: @account.id,
        card_id: card.id,
        comment: { body: "This is a comment" }
      }
    end

    assert_redirected_to card_path(card)
  end

  test "creating a comment requires authentication" do
    sign_out
    card = cards(:active_card)

    post :create, params: {
      account_id: @account.id,
      card_id: card.id,
      comment: { body: "Spam" }
    }

    assert_redirected_to sign_in_path
  end

  test "creating a comment requires board access" do
    card = cards(:other_board_card)

    assert_raises(ActiveRecord::RecordNotFound) do
      post :create, params: {
        account_id: @account.id,
        card_id: card.id,
        comment: { body: "Sneaky" }
      }
    end
  end

  test "creating a comment with empty body fails" do
    card = cards(:active_card)

    post :create, params: {
      account_id: @account.id,
      card_id: card.id,
      comment: { body: "" }
    }

    assert_response :unprocessable_entity
  end

  test "creating a comment enqueues notification job" do
    card = cards(:active_card)

    assert_enqueued_with(job: NotifyRecipientsJob) do
      post :create, params: {
        account_id: @account.id,
        card_id: card.id,
        comment: { body: "Check this out" }
      }
    end
  end
end
```

### Model Tests

Test domain behavior thoroughly:

```ruby
class Card::AssignableTest < ActiveSupport::TestCase
  test "assigning a user works" do
    card = cards(:active_card)
    user = users(:member)

    card.assign(user)

    assert_includes card.assignees, user
  end

  test "assigning creates an event" do
    card = cards(:active_card)
    user = users(:member)

    assert_difference -> { card.events.count }, +1 do
      card.assign(user)
    end

    event = card.events.last
    assert_equal "card_assigned", event.action
    assert_includes event.assignee_ids, user.id
  end

  test "assigning the same user twice is idempotent" do
    card = cards(:active_card)
    user = users(:member)

    card.assign(user)
    card.assign(user)

    assert_equal 1, card.assignments.where(user: user).count
  end

  test "unassigning removes the user" do
    card = cards(:assigned_card)
    user = card.assignees.first

    card.unassign(user)

    refute_includes card.assignees, user
  end

  test "unassigning creates an event" do
    card = cards(:assigned_card)
    user = card.assignees.first

    assert_difference -> { card.events.count }, +1 do
      card.unassign(user)
    end

    assert_equal "card_unassigned", card.events.last.action
  end

  test "cannot assign user without board access" do
    card = cards(:active_card)
    user = users(:other_board_member)

    assert_raises(Card::InvalidAssigneeError) do
      card.assign(user)
    end
  end
end
```

### Background Jobs

```ruby
class Card::AutoPostponeJobTest < ActiveJob::TestCase
  test "postpones stale cards" do
    stale_card = cards(:stale_card)

    Card::AutoPostponeJob.perform_now

    assert stale_card.reload.postponed?
  end

  test "does not postpone recent cards" do
    active_card = cards(:active_card)

    Card::AutoPostponeJob.perform_now

    assert active_card.reload.active?
  end

  test "creates auto_postponed events" do
    stale_card = cards(:stale_card)

    Card::AutoPostponeJob.perform_now

    assert_equal "card_auto_postponed", stale_card.events.last.action
  end

  test "respects board entropy settings" do
    board = boards(:no_entropy)
    card = cards(:stale_card_on_no_entropy_board)

    Card::AutoPostponeJob.perform_now

    assert card.reload.active?
  end
end
```

## The Philosophy

Write tests that make you confident about deploying to production.

With agents maintaining your test suite, you can afford to be thorough. Cover edge cases. Test error paths. Verify authorization boundaries. Use VCR to test against real API responses.

But keep tests fast. Integrated controller and model tests, not slow browser automation. Fixtures, not factories.

A comprehensive, fast test suite is now achievable. Take advantage of it.
