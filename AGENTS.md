# agent-city

This repository holds the master copies of
the instructions every agent follows across
Gastly92's repos. See [README.md](README.md)
for how other repos use them.

- Follow [REVIEWING.md](REVIEWING.md) for
  all pull request work here, as in every
  other repo:
  @REVIEWING.md
- Follow [WORKFLOW.md](WORKFLOW.md) when
  authoring pull requests here, as in
  every other repo:
  @WORKFLOW.md
- Follow [PREFERENCES.md](PREFERENCES.md)
  for local time and notifications:
  @PREFERENCES.md
- Follow [CONTINUITY.md](CONTINUITY.md)
  for decisions and session handoffs:
  @CONTINUITY.md
- A change to a file here is a change to
  every repo that copies it. When one
  merges, copy the file unchanged into each
  repo that uses it, one pull request per
  repo. Roll out new master files with
  their AGENTS.md imports and all master
  copies that reference them, in the
  same PR. Never leave a reference to
  a missing master copy. Preserve the
  repo-specific guidance.
- Lines max 45 chars, so the copies pass
  the line check in the repos that have
  one. CI's `Line length` job runs
  `.github/scripts/check-lines.py`, a copy
  of the one in `Gastly92/ios-template`.
  Run it before pushing; it reads only
  files git tracks.
