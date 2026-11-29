# Mister: guide for Claude Code

Mister is an engine-first football manager game and the testbed for an
AI-assisted development framework (the "harness"). Read `docs/vision.md`
before doing anything else.

## Sources of truth

- `docs/vision.md`: what we're building and why
- `docs/inception.md`: scope (IN / OUT / UNRESOLVED), risks, trade-offs
- `docs/roadmap.md`: milestones and order
- `docs/process.md`: how work flows. Follow it.
- `docs/adr/`: architecture decisions. Never contradict an accepted ADR; propose a new one instead.
- `docs/specs/`: approved specs. A spec is approved when its PR is merged.
  Only implement against an approved spec.
- `docs/milestones/`: task lists per milestone
- `docs/experiments/`: framework lessons and spike notes

## Hard rules

- One task = one issue = one branch = one PR. Keep PRs small.
- No implementation without an approved spec linked from the issue. Every
  behavior change ships with tests in the same PR, written test-first; only
  docs-only or config-only changes are exempt.
- `packages/engine` is pure: no I/O, no `Date.now()`, no `Math.random()`.
  All randomness goes through the injected, seeded `Rng`.
- Dependency rule: `packages/engine` never imports from adapters (CLI, UI,
  data loader) or from `packages/harness`.
- The event log is the source of truth. Stats and the súmula are derived
  from events, never tracked separately.
- Do not modify a test in the same PR as the code it tests unless the spec
  changed. If you must, state it explicitly in the PR description and say why.
- Dependencies: ask before adding any. Exact version pins, package version
  published at least 30 days ago (enforced by pnpm `minimumReleaseAge`, see
  ADR-0006), lockfile committed, run an audit.
- Use football domain language in code (`pass`, `press`, `coverage`, `zone`).
  English for all code, comments and docs.
- Spikes live on `spike/*` branches and are never merged. Their note in
  `docs/experiments/` lands by its own small docs PR.
- Never merge a PR. The human merges.
- Nothing machine-specific in anything public (PR descriptions, issues,
  commit messages, docs): no local paths, usernames, hostnames, or the
  versions of tools installed on one machine. Use placeholders
  (`<workspace>`, `Node 20`). The project's pinned versions (`.nvmrc`,
  `packageManager`, `engines`) are part of the repo and may be named.
- GitHub Actions: never use the `pull_request_target` trigger. Never
  interpolate untrusted event data (PR titles, branch names, issue bodies,
  commit messages) into a `run:` step with `${{ }}`; pass it through `env:`
  and use the variable (`"$TITLE"`) instead.
- Create and edit files only with file-editing tools, never through shell
  heredocs, `echo` or other redirection: a shell edit can execute what it's
  meant to write (see `docs/experiments/0002-heredoc-incident.md`).
- Run every task by the task workflow in `docs/process.md`: when to stop and ask, and when to decide and flag.

## Conventions

- Commits: [Conventional Commits](https://www.conventionalcommits.org/)
  (`feat:`, `fix:`, `docs:`, `chore:`, `test:`, `refactor:`, `ci:`).
- Attribution: commits end with the `Co-Authored-By: Claude …` trailer and
  PR descriptions with the "🤖 Generated with Claude Code" line. Nothing
  else: no session links or other trailers.
- Branches: `<issue#>-<slug>`, for example `12-engine-purity-lint`. Spikes:
  `spike/<topic>`.
- PRs are squash-merged; the PR title becomes the commit message, so it
  follows Conventional Commits too.

## PR descriptions

`.github/pull_request_template.md` defines the sections, their format and
which are optional; follow it exactly. `gh pr create` doesn't
apply the template on its own: start the body from that file and pass it
with `--body-file`.

## Issues and specs

New issues use `.github/ISSUE_TEMPLATE/task.md`. New specs start from
`docs/specs/0000-template.md`; ADRs from `docs/adr/0000-template.md`.

## Commands

_Filled during Sprint 0: each task's PR adds the commands it introduces._

Setup (once per machine; versions from ADR-0006):

- `nvm install` installs the Node version in `.nvmrc`, alongside any others.
- `nvm use`, then `npm install -g pnpm@10.34.9`: pnpm for that Node only
  (the version in `package.json`'s `packageManager`).

Every shell, inside the repo:

- `nvm use`: switch to the pinned Node. Installs fail on any other Node or
  pnpm version (`engine-strict` in `.npmrc`).
- `pnpm install`: install workspace dependencies. Refuses package versions
  younger than 30 days.

Checks:

- `pnpm typecheck`: type-check every package with `tsc`. The strict
  settings live in `tsconfig.base.json`, which each package's
  `tsconfig.json` extends; `noEmit` there means no files are written.
- `pnpm test`: run every package's tests once with Vitest, from the root
  (`vitest.config.ts` lists `packages/*` and `apps/*` as projects). Tests
  live next to the code as `*.test.ts`. `pnpm vitest` runs them in watch
  mode.
