# agent-city

Instructions every agent follows across
Gastly92's repos, kept in one place.

## What's here

- **[`REVIEWING.md`](REVIEWING.md)**: how
  agents review pull requests, answer
  findings, watch for re-review readiness
  and sign off.
- **[`WORKFLOW.md`](WORKFLOW.md)**: how
  authors notify the maintainer, watch
  their PRs and conserve shared CI
  capacity.

## How a repo uses it

Each repo keeps an **identical copy** of the
file it uses. Nothing is fetched at run
time, so every change reaches a repo as a
reviewable pull request.

In each repo:

- `REVIEWING.md`: a copy of the file here.
- `WORKFLOW.md`: a copy of the file here.
- `AGENTS.md`: the repo's shared
  instructions, with lines pointing to both
  files (`@REVIEWING.md` for reviews and
  `@WORKFLOW.md` for authoring pull
  requests).
- `CLAUDE.md`: `@AGENTS.md`, plus anything
  only Claude needs.

An agent that loads a different file by
default gets a short file of its own that
points to `AGENTS.md`.

## Changing a rule

1. Change the file here, through a pull
   request reviewed like any other.
2. Copy it, unchanged, into each repo that
   uses it, one pull request per repo.

Lines stay within 45 characters, the limit
in the repos that check it. CI's
`Line length` job runs
`.github/scripts/check-lines.py`.
