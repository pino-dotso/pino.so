# Contributing to FormFlow

Thank you for your interest in contributing! Here's how to get started.

## Development Setup

1. Fork and clone the repo
2. Install dependencies: `pnpm install`
3. Copy `.env.example` to `.env.local` and fill in values
4. Run `pnpm db:migrate` to set up the database
5. Start the dev server: `pnpm dev`

## Commit Convention

We follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add payment field type
fix: correct required field validation
docs: update API docs
chore: bump dependencies
refactor: simplify analytics query
test: add form submission tests
```

## Branch Naming

- `feat/short-description` — new features
- `fix/short-description` — bug fixes
- `docs/short-description` — documentation changes
- `chore/short-description` — maintenance tasks

## Pull Request Guidelines

- Keep PRs focused and small — one feature or fix per PR
- Write a clear description of what changed and why
- Add or update tests where relevant
- Make sure `pnpm lint` and `pnpm type-check` pass before opening a PR

## Code Style

- TypeScript strict mode is enabled — no `any` unless unavoidable
- Use Tailwind utility classes; avoid inline styles except for dynamic values
- Use Prisma for all database access — no raw SQL
- Keep API routes thin; business logic goes in `lib/`

## Reporting Issues

Please include:
- Reproduction steps
- Expected vs actual behavior
- Environment (OS, Node version, browser)

## License

By contributing, you agree your work is licensed under the [MIT License](LICENSE).
