# Notes for AI agents

## Git workflow

Commit to the default branch and push; every commit should leave this
checkout. A branch is fine only for a day or for one open pull request:
merge or delete it when done, and delete it when its PR merges. No
long-lived `ai/*`, `codex/*` or topic branches, and live jobs (cron,
services, benchmarks) run from the default branch. Without write access,
push to your own fork and open a PR. Full policy: homelab
`agents/GIT_WORKFLOW.md`.

## Code review of uncommitted changes

Before committing, run `review.sh` (from `~/bin`, on PATH) in the repo to get a
review of staged, unstaged and untracked changes. Default is a pi agent on the
local router `review` model with read-only repo tools for cross-referencing;
`-b router|claude|codex` picks another backend, `-m MODEL` the model,
`-f "text"` a focus, `--dry-run` lists what would be reviewed,
`--pr N` reviews Gitea pull request N. Exit 2 means
nothing to review. The prompt is `docs/review.md`, else `review.md`, if the repo has one;
otherwise the shared default plus this repo's AGENTS.md/CLAUDE.md rules. Treat
findings as advice and verify them before acting.
