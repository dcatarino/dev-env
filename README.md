# dev-env

Reusable agent skills and shared Odoo instructions for **Claude Code**,
**Codex**, **Cursor** and **Hermes**.

## How it reaches an agent

There is nothing to install from here.
[360-work-env](https://github.com/dcatarino/360-work-env) imports the Odoo
skills and `odoo-agent.md` from this repository's `main` into every local
customer environment. After merging a change here:

```bash
360-work skills
```

Then start a new agent session: running sessions keep the context they started
with.

## Layout

- `odoo-agent.md` — shared Odoo instructions, included in each environment's
  `CLAUDE.md` and `AGENTS.md`.
- `odoo-dev-skills/<skill-name>/SKILL.md` — skills for Odoo work.
- `meta-skills/<skill-name>/SKILL.md` — skills about this repository and the
  agents themselves; 360-work-env does not import them.
- `tests/` — tests of the skills' scripts (`bash tests/odoo-ship-test.sh`).

A skill may also ship `references/`, which the agent loads only when it needs
them, and `scripts/` with executable helpers. The whole folder is imported.

## Skills

Odoo skills (`odoo-dev-skills/`): `dr`, `development-request`, `decide`, `followup`,
`odoo-commit`, `odoo-staging-branch`, `odoo-pr`, `odoo-ship`, `odoo-integrations`,
`run-odoo-tests`, `test-odoo-ui`. `development-request` produces
evidence-backed implementation plans with confirmed ownership, observable
slices, and explicitly gated test execution. `odoo-ship` ships a committed
change to `<version>` and `<version>-staging` in one script run (PRs, staging
cherry-pick with the manifest-version conflict resolved, `/run-tests`, `/check-security`) and
watches the CI run in the background; with `--merge-staging` (the default for a
customer repository) it squash-merges the staging PR once everything passed,
with `--merge` both PRs, and it ends with a consultant handoff. `decide`
(`/decide <link or pasted text>`) turns a customer message into a verdict per
point, one recommendation and a reply, and keeps the customer's decisions in
one log. `followup`
writes one short message to a customer, consultant or colleague about a ticket
and saves it in the ticket's notes folder. `dr`
(`/dr <id> [plan|ship] [merge]`) runs the whole development-request loop on top
of them: read the request, work in its own 360-work task worktree on
`<version>-request-<id>`, implement, test, ship, hand off, and report its
progress as a 360-work lane.

Meta skills (`meta-skills/`): `self-improvement-dev-env` improves this
repository's prompts and skills from recent agent sessions;
`simplify-last-response` rewrites the previous assistant response in shorter,
plainer language. To use one, ask an agent in this checkout to follow its
`SKILL.md`.

`development-request` and `dr` read live 360 ERP records through the 360 ERP
Odoo MCP, which must be configured and signed in for the agent you use.
