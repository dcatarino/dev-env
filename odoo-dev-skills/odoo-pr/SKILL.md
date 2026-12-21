---
name: odoo-pr
description: This skill should be used when the user asks to push a branch or open/update a GitHub pull request for an Odoo/360ERP repository — e.g. "open a PR", "create a PR against 18.0", or a PR request following a commit. Covers using the gh CLI, the target branch, the PR title convention, triggering CI with /run-tests and /check-security comments, and GitHub authentication.
version: 1.2.0
---

# Open a pull request

Use this only when the user **explicitly asks** to push or open a pull request.
Never push or open PRs on your own initiative.

In 360ERP repos, the `odoo-ship` skill's script runs the push, PR and
`/run-tests` and `/check-security` steps below (and the staging pair) in one go; this skill stays the
reference and covers personal repos.

## Prerequisites

- The change is committed (see the `odoo-commit` skill). The branch name does
  not have to match the commit's identifier — committing a different
  task/ticket/request on an existing branch is a normal workflow.
- Use the `gh` CLI from PATH — do not fall back to raw GitHub REST calls.

## Create the PR — 360ERP org repos

PRs target the repository's Odoo version branch (`18.0`, `20.0`, ...):

```bash
git push -u origin <feature_branch>
gh pr create --base <version> \
  --title "[task-XXXX] module_a,module_b: concise description" \
  --body "..."
```

- The title follows the commit subject format: identifier in brackets, affected
  module(s), concise description.
- The body briefly says what changed, why, and how it was validated.
- To update an existing PR's description, start from
  `gh pr view <pr_number> --json body --jq .body`; a scratchpad copy may be
  gone.

Immediately after creating the PR, post one fresh `/run-tests /check-security`
comment. The
initial push may have had no PR yet, so do not comment before creation and then
again after it; comment once after the PR exists:

```bash
gh pr comment <pr_number> --body "/run-tests /check-security"
```

`/run-tests` dispatches the `test.yml` workflow on the PR's head branch, so the
run never shows up in `gh pr checks`. Watch it as a background task with
`odoo-ship`'s `scripts/watch_ci.sh <branch>`, and report the result.

## Push/update a PR — 360ERP org repos

After every explicitly authorized `git push` that succeeds **and updates the
remote branch**, locate an open PR for the current branch. If one exists, post
exactly one fresh `/run-tests /check-security` comment for that push action:

```bash
pr_number="$(gh pr list --head "$(git branch --show-current)" --state open --json number --jq '.[0].number')"
if [ -n "$pr_number" ]; then
  gh pr comment "$pr_number" --body "/run-tests /check-security"
fi
```

- Do nothing when the branch has no open PR.
- If the push is followed by PR creation, post the single comment immediately
  after creating the PR instead of commenting twice for the same push action.
- A `/run-tests /check-security` comment for an earlier commit never
  satisfies this rule for a later remote-updating push.

## Create the PR — personal repos (e.g. `dcatarino/*`)

PRs target `main`, use a plain descriptive title (no `[task-XXXX]` prefix,
no task identifier needed), and there is no `/run-tests` or `/check-security` pipeline — skip the
CI comments, including after pushes. See the auth notes below for pushing.

## Auth model

Use the host's authenticated `gh` CLI for both 360ERP and personal
repositories. Check it with `gh auth status`; when a login is needed, ask the
user to type `! gh auth login --web` in the session.

**Never** probe the git credential helper, `gh auth token`, git config, or
environment variables to extract tokens — this is blocked and wastes the
session.

## After finishing

Report: the branch pushed, the PR URL, and whether `/run-tests` and `/check-security` were commented.
