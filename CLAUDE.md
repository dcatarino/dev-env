# dev-env — repository guide

This is my personal **development environment repository**, shared across Claude
Code, Codex, Cursor and Hermes. It is the source of truth for reusable skills
and shared Odoo agent instructions. Nothing installs it directly: 360-work-env
(`dcatarino/360-work-env`) imports it from `main` into every local customer
environment.

## What working in this repo means

When you're in this repo, the task is to **author, edit, review, or improve the
development environment artifacts** — not to perform the workflows that its
skills describe.

- **Do not invoke these skills as workflows just because a request seems to match
  their description.** Here, each `SKILL.md` is an artifact to maintain, not a
  procedure to run. (If I explicitly type `/<skill-name>`, that's different —
  honor it.)
- Treat the skills' own instructions (e.g. the Odoo `[ticket-XXXX]` commit format,
  the staging-branch steps) as content you maintain, not rules you must follow
  while editing this repo.
- **Exception:** `self-improvement-dev-env` is a workflow meant to run *on* this
  repo. It is manual-only (`disable-model-invocation: true`) — follow it when I
  invoke `/self-improvement-dev-env`.

## Layout

- `odoo-dev-skills/<skill-name>/SKILL.md` — one folder per skill (Odoo work).
- `meta-skills/<skill-name>/SKILL.md` — skills about the dev environment itself
  (`self-improvement-dev-env`, `simplify-last-response`). 360-work-env does not
  import these.
- `odoo-agent.md` — shared Odoo agent instructions. 360-work-env includes it in
  each environment's `CLAUDE.md` and `AGENTS.md`, so edits here change agent
  behavior in every customer environment.
- `tests/odoo-ship-test.sh` — tests of `odoo-ship`'s scripts.
- `README.md` — human-facing overview.

Edits reach the environments only after the merge to `main` and a
`360-work skills` run.

## Editing skills

- Keep the `SKILL.md` frontmatter intact: `name`, `description`, `version`.
- Bump `version` when you change a skill's behavior.
- Match the existing tone and structure of the other skills, and keep each
  `description` specific enough that the right skill stays discoverable.
- Keep changes focused (KISS/YAGNI) — don't refactor unrelated skills.
- `/workspaces/360_integrations`, `/workspaces/Integrations-<Customer>` and
  similar paths in skills are placeholders: 360-work-env maps them to the
  environment's own folders on import. It does not map them in `odoo-agent.md`.
- `odoo-agent.md` and the skills run in local 360-work environments, on macOS
  and in several harnesses. Ship no script that needs another setup.
- Validate shell changes with `bash -n` and `bash tests/odoo-ship-test.sh`; run
  `shellcheck` when available.

## Commits in this repo

This meta-repo is not an Odoo project, so the Odoo rules from my global agent
instructions (per-change ticket identifier, plan-mode gate, pre-commit,
`/run-tests` CI comments) do **not** apply to changes made here. Those
instructions only exist in local 360-work environments, whose own `CLAUDE.md`
includes `odoo-agent.md`. This repo has no CI pipeline; never comment
`/run-tests` on a `dev-env` push or PR.

Use plain, descriptive commit messages in the style of the existing history,
ending with a `Co-Authored-By` trailer naming the model that authored the
change. Only commit or push when I ask.
