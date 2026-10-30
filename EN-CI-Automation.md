# CI & PR Automation

SniShaper uses a **single build workflow** (microsoft/winget-pkgs style) to drive all CI and PR bots. There is no workflow_run chain and no separate status-listener workflow.

## Workflow overview

| File | Responsibility |
|------|----------------|
| `.github/workflows/build.yml` | The only build workflow: direct pushes to main build, PRs get the CLA gate + full matrix + bot invocation |
| `.github/workflows/cla.yml` | Contributor agreement: sign guidance on PR open, `/agree` handling, reviewer assignment, CI restart |
| `.github/workflows/review-status.yml` | Human review state → labels (CHANGES_REQUESTED / APPROVED) |
| `.github/scripts/bots/common.sh` | Shared library: exemption list, `gh_retry`, `sync_labels` mutex groups, `bot_comment` anchor upsert |
| `.github/scripts/bots/ci-diagnose.sh` | CI failure diagnosis: downloads failed job logs and produces the five-element diagnosis |
| `.github/scripts/bots/labels.sh` | Label utilities |

Removed: `pr-ci.yml`, `ci-status.yml` (the old workflow_run chain, collapsed into `build.yml`).

## build.yml trigger matrix

| Event | Behavior |
|-------|----------|
| `push` to main | Build only (no bots) |
| `pull_request` (opened / synchronize / reopened) | CLA gate → build → bots |
| `workflow_dispatch` (manual) | Build only |

Key points:

- **Gate**: the matrix only runs when the PR author is exempt or the PR carries the `cla-signed` label; otherwise everything is skipped (neutral grey, not a red X).
- **Concurrency**: one build per PR (`build-<PR-number>` group); a newer push cancels the stale matrix.
- **tests job**: removed — CI is build-and-smoke only; the regression tests (`go test -race -tags with_gvisor ./...` plus the frontend `tsc --noEmit`) are run locally by developers, scope in `docs/regression-tests_EN.md` in the repository.
- **Performance benchmarks**: CI does not run benchmarks (shared runners are too noisy); developers validate performance changes on their own machines with benchstat — methodology in `docs/benchmarks_EN.md` in the repository.
- **ci job**: a stable single-point summary check name for branch protection.
- **bot-report job**: after the build, the syntax-review-bot posts comments and writes labels.

## CLA flow (cla.yml + policy-bot)

1. PR opened → the policy-bot posts a sign-guidance comment and the `cla-pending` label.
2. The **PR author** comments anything containing `agree` → `cla-signed` label + confirmation reply + reviewer assignment (`Snishaper`, skipping the author) + `reviewers-assigned` label.
3. After signing, cla.yml **reruns the PR's pull_request build run** (not workflow_dispatch — dispatched checks never show up in the PR merge box; a rerun keeps the original event so the checks land in the merge box in place).

## State-machine labels

Nine labels; `sync_labels` enforces the mutex groups:

- `{cla-pending, cla-signed}` mutually exclusive
- `{ci-running, ci-failed, ci-passed}` mutually exclusive
- `{changes-requested, approved}` mutually exclusive
- A new CI round (adding `ci-running`) also clears `syntax-review`, `changes-requested` and `approved`

One round: push → `ci-running` → (success: `ci-passed` + `syntax-review` / failure: `ci-failed` + `changes-requested`) → stop.

## CI failure diagnosis

On CI failure the syntax-review-bot posts a **fresh** diagnosis comment per round (anchor `<!-- snishaper-bot:ci-diagnostic:<run_id> -->`) with five elements per failed job: pipeline/platform/arch, error type, location, summary (raw log line), and job/run links. Diagnostic logs are downloaded with the workflow's GITHUB_TOKEN (`actions: read`) via curl; do **not** add an `Accept: text/plain` header (the logs endpoint returns 415).

## Known GitHub behaviors (pitfalls)

- **A push that carries workflow-file changes drops its own synchronize trigger** — the new workflow definition only takes effect from the next push.
- **Dependabot-triggered runs receive no repo secrets** — `pull_request` runs initiated by Dependabot get no secrets injected, so the syntax-bot App credentials are empty. The `mark CI running` and `bot-report` jobs therefore carry `github.actor != 'dependabot[bot]'` in their `if`: Dependabot runs skip these two steps (the build matrix still runs), while human-triggered runs drive the state machine normally.
- **The `secrets` context is not available in job-level `if`** (fails with `Unrecognized named-value: 'secrets'`; the workflow dies with zero jobs) — branching on secret presence must be done at step level, or via conditions like `github.actor`.
- When a PR branch's merge-base is old, parallel cherry-picks against main dirty the merge ref and synchronize triggers get dropped. **Always base test/feature branches on the latest main.**
- Bot label writes never re-trigger the build (`labeled` is not a trigger type), so there is no label → workflow → label feedback loop.
