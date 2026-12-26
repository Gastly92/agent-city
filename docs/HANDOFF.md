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

- [x] Gastly92/ios-template#86, merged
  Dec 26: in an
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

- [x] Gastly92/agent-city#9, merged
  Dec 26: WORKFLOW.md
  and REVIEWING.md say how to report and
  verify legitimate CI reuse. The hourly
  allocation retry policy is unchanged.

### Phase 3: rollout

Opened Dec 26 after both PRs above
merged; six merged the same day. One
docs-only PR per repo, each copying
every master unchanged (they match
agent-city main at 8a4178b) and keeping
the repo's own guidance.

- [x] Gastly92/ios-template#87: the
  masters only.
- [x] Gastly92/one-hundo#155
- [x] Gastly92/novarena#148
- [x] Gastly92/less-money#54
- [x] Gastly92/hold-the-exif#34
- [x] Gastly92/program-flies#40
- [ ] Gastly92/one-very-last-story#65:
  signed off at 1eb9667, not merged.

Each app's PR, besides the masters:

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

Claude watches one-very-last-story#65
through merge, then ticks its box and
closes this section. Still open after
that, each in its own repo's docs, not
here:

- hold-the-exif's check on a real iPhone
  (`docs/PRODUCT.md`, "Still to verify").
  Owner: the maintainer, on the phone.
- The failed screen jump (ios-template
  `docs/CI-IMPROVEMENTS.md`, "A failed
  screen jump"): tracked, nothing built.
