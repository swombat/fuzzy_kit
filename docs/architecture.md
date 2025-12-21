# Architecture

## High-Level Overview

[TODO: Add architecture diagram or description]

## Core Concepts

### Multi-Tenancy

[TODO: Describe tenancy model - see best-practices/multi-tenant-authentication.md]

### Domain Model

[TODO: Document key domain entities and relationships]

## Design Principles

Following the patterns documented in `best-practices/`:

- **Rich models, thin controllers** - Business logic lives in models
- **Everything is a resource** - RESTful design for all actions
- **State as records** - Model state changes as separate records, not booleans
- **Delegated types** - For polymorphic content with shared behavior

## Key Subsystems

### Authentication & Authorization

[TODO: Document auth approach]

### Background Processing

Using Solid Queue for async jobs. Jobs inherit from `ApplicationJob`.

### Real-time Updates

Using Solid Cable with Turbo Streams for live updates.

### Caching

Using Solid Cache for application caching.

## External Integrations

### Icons: Lucide

Using [lucide-rails](https://github.com/heyvito/lucide-rails) for SVG icons.

```erb
<%= lucide_icon("icon-name", class: "w-6 h-6 text-gray-500") %>
```

Browse icons at https://lucide.dev/icons
