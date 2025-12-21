# File System Structure

## Overview

Standard Rails 8.1 structure with some conventions.

```
fuzzy_kit/
├── app/
│   ├── assets/           # Static assets
│   │   ├── builds/       # Compiled assets (gitignored internals)
│   │   ├── images/       # Image files
│   │   ├── stylesheets/  # CSS (non-Tailwind)
│   │   └── tailwind/     # Tailwind entry point
│   ├── controllers/      # Request handlers
│   │   └── concerns/     # Shared controller behavior
│   ├── helpers/          # View helpers
│   ├── javascript/       # JS via importmap
│   │   └── controllers/  # Stimulus controllers
│   ├── jobs/             # Background jobs (Solid Queue)
│   ├── mailers/          # Email sending
│   ├── models/           # Domain models
│   │   └── concerns/     # Shared model behavior
│   └── views/            # ERB templates
│       ├── layouts/      # Application layouts
│       └── pwa/          # PWA manifest & service worker
├── bin/                  # Executable scripts
├── config/               # Rails configuration
├── db/                   # Database schema & migrations
├── docs/                 # Project documentation
│   └── best-practices/   # Rails patterns guide
├── lib/                  # Library code
├── public/               # Static public files
├── test/                 # Test suite
└── vendor/               # Third-party code
```

## Conventions

### Controllers

- Namespaced by feature area (e.g., `Admin::`, `Api::`)
- Actions as resources (e.g., `Cards::ClosuresController` for closing cards)

### Models

- Concerns for traits (single model) and mixins (shared behavior)
- Rich domain methods, not anemic data containers

### JavaScript

- Stimulus controllers in `app/javascript/controllers/`
- Registered via `controllers/index.js`

### Views

- Partials prefixed with underscore
- Layouts in `app/views/layouts/`

## Key Files

| File | Purpose |
|------|---------|
| `config/routes.rb` | URL routing |
| `db/schema.rb` | Current database schema |
| `Gemfile` | Ruby dependencies |
| `config/importmap.rb` | JavaScript dependencies |
