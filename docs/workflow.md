# How we work

How the maintainer and the AI team run Dukkan. Contributor rules live in [AGENTS.md](../AGENTS.md).

## Team

| Role | Who | Owns |
|---|---|---|
| Maintainer | Gamal | Scope, priorities, final review, merge, releases |
| Pair developer | Claude Code (main session) | Code and tests, written together with the maintainer |
| Product manager | `product-manager` agent | Draft specs in `docs/specs/` and draft Linear issues. The maintainer approves both. |
| Tester | `qa-tester` agent | Checks each pull request against its acceptance criteria and writes missing tests. Edits test files only. |

## Tools

| Need | Tool |
|---|---|
| Planning | Linear. Cycles of 2 weeks. States: Backlog, Todo, In Progress, In Review, Done. |
| Public issues | GitHub Issues, synced to Linear |
| Code, review, CI/CD | GitHub pull requests and GitHub Actions |
| Docs | Markdown in `docs/`, opened in Obsidian as a vault |
| Questions and ideas | GitHub Discussions |
| Demo hosting | Render (app) + Neon (PostgreSQL), free tiers |
| Self-hosting | One Docker image, `docker compose up` |

## Loop for each issue

1. **Spec.** The product-manager agent writes `docs/specs/<slug>.md` with acceptance criteria. The maintainer approves it, then it becomes Linear issues.
2. **Pick.** The maintainer moves an issue to In Progress and copies its branch name from Linear.
3. **Build.** Maintainer and Claude write the failing test, then the code, until `make check` passes.
4. **Pull request.** Links the issue. Linear moves it to In Review.
5. **Verify.** CI passes, then the qa-tester agent checks every acceptance criterion.
6. **Merge.** The maintainer reviews and squash-merges. Linear moves the issue to Done.
7. **Ship.** Every merge to `main` deploys the demo. A `vX.Y.Z` tag publishes a release.

## Rules

- `main` is always deployable.
- One issue, one branch, one pull request, one squashed commit.
- Every architecture decision gets an ADR in `docs/adr/`.
- Each phase introduces one new engineering concept, recorded in its ADR.
