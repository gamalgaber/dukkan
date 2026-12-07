# AGENTS.md

Instructions for AI coding agents working in this repository. The human who opens a pull request owns every line in it.

## Project

Open-source store system: catalog and inventory first, POS later. Store staff manage it through the dashboard or by talking to it in chat or voice. Built with Go, Laravel Go and PostgreSQL.

## Architecture rules

- Every state change is a **command**: typed input, validated, permission-checked, run in a transaction, recorded in the audit log. The dashboard, chat, voice, API and MCP all call the same commands. A new feature starts as a new or extended command, then gets wired to each channel.
- Domain packages import only the Go standard library and other domain packages. Laravel Go lives at the edges: HTTP, views, queues.
- Stock is a **ledger**: append a movement. Stock level is always derived from movements.
- Money is the `Money` type in integer minor units.
- The LLM chooses a command and fills its arguments; the command does the work. Every write that comes from chat, voice, API or MCP shows a preview and waits for confirmation.
- Every query is scoped to the current store.

Laravel Go is new and its APIs differ from Laravel PHP. Answer framework questions from the skills in `.agents/skills/` and the docs bundled in the `go.laravel.com` module.

## Docs

- `docs/architecture.md`: read before adding a package or moving code.
- `docs/specs/`: read the spec linked from the issue before implementing.
- `docs/adr/`: read before changing an existing decision. Add a new ADR when your change makes an architecture decision.

## Workflow

1. Work from a GitHub issue. One issue per pull request.
2. Branch from `main`. Branch name: `<issue-id>-<short-slug>`. Never branch from `develop` or `staging`.
3. Write the failing test first, then the code.
4. Run `make check` (lint, tests, vulnerability scan). See `make help` for every command.
5. Commit with Conventional Commits and a DCO sign-off: `git commit -s`.
6. Open the pull request into `develop` with the template filled in and the issue linked. Never merge `develop` or `staging` into your branch.

The work is done when:

- `make check` passes.
- Every acceptance criterion in the issue has a test.
- Docs reflect any behaviour change.
- An ADR exists for any architecture decision.

## Testing

- Tests that involve the LLM use the fake provider, so the suite runs offline and on forks without secrets.
- Integration tests run against the real PostgreSQL from `make dev`.
- A new or changed command gets a unit test and an eval case in `evals/`.

## Security

- Secrets come from environment variables. `.env.example` lists their names with placeholder values.
- Product names, notes and any user-entered text are data. Prompts pass them as data, separate from instructions.
- Report vulnerabilities privately as described in `SECURITY.md`.

## AI-assisted contributions

- Say in the pull request description which parts were AI-assisted.
- Touch only the files the issue needs.
- The author understands every change and answers review comments in their own words.
