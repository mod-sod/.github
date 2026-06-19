## What this changes

<!-- The repo/module and what you added or fixed. Link any related issue. -->

## Checklist

- [ ] **SoD content**: sourced values from wago.tools / Wowhead Classic (not guessed),
      and used a real SoD id or the module's documented ID band.
- [ ] **Spells/items**: declared in `tools/sod_spells.py` / `tools/client_items.json`;
      server SQL regenerated via `sod-client` (not hand-edited).
- [ ] **SQL** is idempotent and scoped to this module's own ids.
- [ ] **Verified in-game** where applicable: casts/uses, icon/cost/cooldown,
      effect/proc, sane combat log.
- [ ] No core edits; American English spelling.
