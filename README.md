# agent-city

Shared agent instructions for Gastly92's
repos.

- REVIEWING.md: review and sign-off.
- WORKFLOW.md: PR authoring, readiness,
  watches and CI retry policy.
- PREFERENCES.md: local time and alerts.
- CONTINUITY.md: durable project context and
  handoffs.

Each consuming repo keeps identical copies of
the four master files, imported by AGENTS.md.
CLAUDE.md points to AGENTS.md. Other agent
entry points may do likewise. No runtime
fetch is required.

Change masters by reviewed PR here; after
merge copy them unchanged into each repo, one
PR per repo. Introduce new masters with all
copies and imports together. Preserve
repo-specific instructions. No missing
imports.

Keep guidance concise; remove obsolete or
redundant instructions. Put implementation
details at their source. Lines max 45
characters; CI checks with
`.github/scripts/check-lines.py`.
