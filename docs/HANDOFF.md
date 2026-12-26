# Handoff: open work in agent-city

The live list for this repo's own
cross-repo work, per CONTINUITY.md. Each
app's product work stays in that app's
docs.

## Documentation audit follow-up

Started Dec 26, 2026 by Claude, at the
maintainer's request. Docs only: no
code, CI workflow, version, release or
upload changes. Dot reviews through the
central queue; the maintainer merges.

### Phase 1: ios-template

- [ ] Gastly92/ios-template#86: in an
  app `.github/scripts` is an ignored
  link into `.ci`, so app-owned scripts
  live in tracked paths outside it;
  storefront and privacy claims are
  accurate and scoped; hold-the-exif run
  51943682946 (`[formats] Jump failed`
  on attempt 1, passed on attempt 2 of
  the same SHA) is tracked as its own
  UI-test flake in
  `docs/CI-IMPROVEMENTS.md`. No retry
  classifier or CI behavior changes.

### Phase 2: agent-city

- [ ] Gastly92/agent-city#9: WORKFLOW.md
  and REVIEWING.md say how to report and
  verify legitimate CI reuse. The hourly
  allocation retry policy is unchanged.

### Phase 3: rollout

Starts only after both PRs above merge.
One docs-only PR per repo, each copying
every master unchanged and keeping the
repo's own guidance.

- [ ] ios-template: the masters.
- [ ] one-hundo
- [ ] novarena
- [ ] less-money
- [ ] hold-the-exif
- [ ] program-flies
- [ ] one-very-last-story

In each app's PR, besides the masters:

- Replace stale copies of the template's
  CI explanations in AGENTS.md with
  references to the docs of the template
  release the app pins (all six pinned
  v2.15.2 on Dec 26), `docs/CI-REUSE.md`
  included. Keep the app's own gates and
  settings.
- Fix stale pin claims and misleading
  README setup text.
- Carry the template's script-ownership
  and accurate-claims guidance. No
  workflow pin moves for docs alone.

hold-the-exif only, in its existing
product and agent docs: the retry
behavior, the indigo accent and the
combined 20-item Share Sheet limit;
its stale README. Physical-device
verification stays outstanding there.
The Share-menu poster omission is
already recorded in hold-the-exif#32.

### Next step

Whoever picks this up: read the two PRs'
state, then the boxes above. Tick a box
in the PR that follows the merge, and
add each rollout PR's link as it opens.
