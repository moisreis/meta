# Meta (legacy)

Legacy Ruby on Rails version of [meta-investimentos](https://github.com/moisreis/meta-investimentos). This repository is no longer maintained.

Meta is a portfolio management application for Brazilian asset managers. It tracks investment portfolios, fund positions, applications, redemptions, fund valuations, economic index histories, and performance, and generates monthly PDF reports.

## Status

- **Legacy / unmaintained.** Active development has moved to `meta-investimentos` (Next.js/TypeScript rewrite).
- No new features, fixes, or dependency updates are planned here.

## Stack

- Ruby on Rails 8
- PostgreSQL
- Devise (authentication) and CanCanCan (authorization)
- Tailwind CSS, Turbo/Stimulus (Hotwire)
- Prawn (PDF reports)
- Solid Queue / Solid Cache / Solid Cable

## Local setup (reference only)

```bash
bundle install
bin/rails db:prepare
bin/dev
```

Configuration depends on environment variables (e.g. database credentials) and a working PostgreSQL instance. See `config/` for details.
