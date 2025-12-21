# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

FuzzyKit is a Rails 8.1 application using Ruby 3.4.4 with Hotwire (Turbo + Stimulus), Tailwind CSS, PostgreSQL, and importmap-rails for JavaScript.

## Commands

```bash
# Development
bin/dev              # Start the development server (http://localhost:3333)
bin/setup            # Initial setup

# Testing
bin/rails test                    # Run unit/integration tests
bin/rails test:system             # Run system tests
bin/rails test test/models/user_test.rb           # Single test file
bin/rails test test/models/user_test.rb:42        # Single test at line

# CI (runs all checks)
bin/ci               # Full CI pipeline: setup, rubocop, security audits, all tests

# Linting & Security
bin/rubocop          # Ruby style checking (Rails Omakase style)
bin/brakeman         # Security static analysis
bin/bundler-audit    # Gem vulnerability audit
bin/importmap audit  # JavaScript dependency audit
```

## Architecture Notes

### Best Practices Documentation
The `docs/best-practices/` directory contains Rails architectural patterns. See `docs/best-practices/overview.md` for the index with summaries of each pattern document. Key patterns:
- Multi-tenant authentication with Identity/User separation
- Rich models, thin controllers (domain-driven design)
- Everything as RESTful resources
- State modeling with records instead of booleans
- Delegated types for polymorphic content

### Database Safety
**Never run destructive database commands** (`db:drop`, `db:reset`, `destroy_all`, `delete_all`) on development or production databases. Use test database only for destructive operations. See `.claude/agent-database-safety-rules.md` for full policy.

### Stack
- **Frontend**: Turbo, Stimulus, Tailwind CSS, importmap-rails
- **Background Jobs**: Solid Queue
- **Cache**: Solid Cache
- **WebSockets**: Solid Cable
- **Deployment**: Kamal (Docker-based)
