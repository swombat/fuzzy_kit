# Best Practices Overview

This directory contains Rails architectural patterns extracted from the Fizzy codebase. Each document describes principles that can be applied to new projects without copying code directly.

## Quick Reference

| File | When to Load |
|------|--------------|
| `authentication-spec.md` | **Implementing** auth system (exact classes, schemas, code) |
| `multi-tenant-authentication.md` | Building auth, accounts, teams, or user management |
| `domain-driven-design.md` | Structuring models, controllers, or business logic |
| `restful-resource-design.md` | Designing routes or controllers |
| `concerns-for-organization.md` | Organizing model code or extracting shared behavior |
| `state-modeling-with-records.md` | Modeling status, state machines, or boolean flags |
| `callbacks-done-right.md` | Deciding whether to use callbacks |
| `delegated-types-pattern.md` | Polymorphic content types or shared behavior across models |
| `event-sourcing-and-activity.md` | Activity feeds, audit logs, notifications, webhooks |
| `turbo-patterns.md` | Real-time updates, Turbo Streams, morphing |
| `form-components.md` | Building form inputs, comboboxes, or Stimulus controllers |
| `user-profiles-and-avatars.md` | Avatars, timezones, user preferences, light/dark mode |
| `view-layer-philosophy.md` | Partials, helpers, presenters |
| `testing-philosophy.md` | Test strategy, fixtures, VCR |

## Document Summaries

### authentication-spec.md
**Implementation specification** with exact class names, database schemas, and working code. Includes: Identity, Session, MagicLink, User, Account models; Authentication and Authorization concerns; SessionsController, MagicLinksController, SignupsController; AccountSlug middleware; routes and mailer. Use this when building an auth system from scratch.

### multi-tenant-authentication.md
Core multi-tenancy architecture. Separates Identity (global, email-based authentication) from User (per-account membership and authorization). Covers URL-based tenancy with path prefixes, magic link passwordless auth, session management, role hierarchy (owner/admin/member), and resource-level access control. Load this first when building any multi-tenant SaaS.

### domain-driven-design.md
Philosophy of rich models and thin controllers. Controllers call expressive model methods; business logic lives in models. Covers when services make sense (rarely), how to name domain methods, and keeping controllers as simple CRUD orchestrators. The foundation for all other patterns.

### restful-resource-design.md
Everything is a resource with CRUD operations. Instead of `POST /cards/:id/close`, create a `Cards::ClosuresController`. Covers singular vs plural resources, nested resources, namespace organization, and how to model actions as state changes on resources.

### concerns-for-organization.md
Two uses for concerns: organizing a single model's code into logical chunks (traits), and sharing behavior across models (mixins). Covers naming conventions, file organization, when to extract concerns, and the difference between "this model has these capabilities" vs "these models share this behavior."

### state-modeling-with-records.md
Model state transitions as separate records rather than boolean columns. Instead of `closed: true`, create a `Closure` record with `has_one :closure`. Captures who, when, and why. Covers the pattern, when to use it vs simple booleans, and query patterns.

### callbacks-done-right.md
Callbacks work for "whenever X happens, always do Y" - like creating events after state changes. Avoid them for conditional logic or when the caller should control side effects. Covers good vs bad callback uses, alternatives, and the `after_create_commit` pattern for async work.

### delegated-types-pattern.md
Rails' delegated_types for polymorphic content. A Recording can be a Card, Comment, or Document - each with different behavior but shared infrastructure. Covers when to use delegated types vs STI vs polymorphic associations, and how to organize the shared/specific code.

### event-sourcing-and-activity.md
Single Event model for activity tracking. Polymorphic eventable, JSON particulars for action-specific data, string actions without enums. Covers the Eventable concern, when to create events (callbacks vs explicit), notifications via factory pattern, webhook dispatch, and building activity feeds.

### turbo-patterns.md
Real-time updates with Hotwire. `broadcasts_refreshes` for automatic updates, morphing for smooth DOM updates, user-scoped broadcasts for personalized content. Covers Turbo Streams vs Turbo Frames, CSS `:has()` for empty states, optimistic UI, and animation patterns.

### form-components.md
Building accessible, consistent form inputs. Base input styling, auto-growing textareas, toggle switches, comboboxes with keyboard navigation. Covers Stimulus controller patterns, ARIA attributes, and the HTML-first progressive enhancement approach.

### user-profiles-and-avatars.md
Avatar handling with Active Storage variants, dynamic SVG initials for defaults, deterministic color assignment. Timezone detection via cookie with user override. Light/dark/system theme via localStorage and CSS custom properties. Covers Identity vs User for profiles.

### view-layer-philosophy.md
Partials for reusable markup, helpers for logic in views, presenters rarely. Covers partial naming conventions, when to use helpers vs partials, why View Components aren't used, and keeping views simple.

### testing-philosophy.md
Thorough testing with AI assistance. Integrated tests over mocks, fixtures over factories, VCR for external services. Covers what to test (happy paths, errors, auth boundaries), avoiding system tests, and the confidence-through-thoroughness philosophy.
