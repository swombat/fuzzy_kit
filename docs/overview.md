# FuzzyKit Overview

## What is FuzzyKit?

[TODO: Describe the purpose and goals of FuzzyKit]

## Key Features

[TODO: List main features as they're built]

## Documentation Index

- [Architecture](architecture.md) - System architecture and design decisions
- [File Structure](file_system_structure.md) - Codebase organization
- [Best Practices](best-practices/overview.md) - Rails patterns and conventions
- **Stack**
  - [Nice Partials](stack/nice_partials.md) - Enhanced partials with named content areas

## Getting Started

```bash
bin/setup    # Initial setup
bin/dev      # Start development server (runs on http://localhost:3333)
```

## Tech Stack

- **Framework**: Rails 8.1
- **Ruby**: 3.4.4
- **Frontend**: Hotwire (Turbo + Stimulus), Tailwind CSS
- **Database**: PostgreSQL
- **JavaScript**: importmap-rails
- **Icons**: Lucide (via lucide-rails)
- **Partials**: Nice Partials (named content areas)
- **Background Jobs**: Solid Queue
- **Cache**: Solid Cache
- **WebSockets**: Solid Cable
- **Deployment**: Kamal
