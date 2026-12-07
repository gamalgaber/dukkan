# How we work

How the maintainer and the AI team run Dukkan. Contributor rules live in [AGENTS.md](../AGENTS.md).

## Team

| Role | Who | Owns |
|---|---|---|
| Maintainer | Gamal | Scope, priorities, final review, merge, releases |
| Pair developer | Claude Code (main session) | Code and tests, written together with the maintainer |
| Product manager | `product-manager` agent, started with `/pm` | Draft specs in `docs/specs/` and draft Linear issues. The maintainer approves both. |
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

## Branches

| Branch | Holds | Deploys to |
|---|---|---|
| `main` | Released code | Production demo |
| `staging` | The release under test | Staging |
| `develop` | Every ticket in review, merged together for testing | Development |
| `<issue-id>-<short-slug>` | One ticket, branched from `main` | None |
| `release/DD-MM-YYYY` | The tickets chosen for one release, branched from `main` | None |
| `hotfix/<issue-id>-<short-slug>` | An urgent production fix, branched from `main` | None |

`develop` and `staging` are test branches: nothing flows out of them. Each ticket branch stays independent, so a ticket that fails testing never blocks the others.

1. **Ticket.** Branch from `main`. Pull request into `develop`, merged to test it on development.
2. **Release.** Branch `release/DD-MM-YYYY` from `main` and merge the approved ticket branches into it. Pull request into `staging` to test the release.
3. **Ship.** Pull request from the release branch into `main`. Tag `vX.Y.Z`.
4. **Sync.** Pull requests from `main` into `staging` and into `develop`.
5. **Hotfix.** Branch from `main`, pull request into `main`, then sync.

`main`, `staging` and `develop` accept changes only through pull requests, merged with a merge commit. Force pushes and deletion are blocked.

## Loop for each issue

1. **Spec.** The product-manager agent writes `docs/specs/<slug>.md` with acceptance criteria. The maintainer approves it, then it becomes Linear issues.
2. **Pick.** The maintainer moves an issue to In Progress and copies its branch name from Linear.
3. **Build.** Maintainer and Claude write the failing test, then the code, until `make check` passes.
4. **Pull request.** Into `develop`, linking the issue. Linear moves it to In Review.
5. **Verify.** CI passes, then the qa-tester agent checks every acceptance criterion.
6. **Merge.** The maintainer reviews and merges into `develop`.
7. **Ship.** The ticket goes out in the next release branch, as described in Branches. Linear moves the issue to Done when it reaches `main`.

## Rules

- `main` is always deployable.
- One issue, one branch. The branch reaches `main` only through a release or hotfix branch.
- Every architecture decision gets an ADR in `docs/adr/`.
- Each phase introduces one new engineering concept, recorded in its ADR.
