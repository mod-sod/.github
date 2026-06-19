# Season of Discovery for AzerothCore

Recreating *World of Warcraft* **Season of Discovery** (SoD) content on
[AzerothCore](https://www.azerothcore.org/) — class **runes**, spells, and the world
encounters that gate them — for the WotLK **3.3.5a** client, as modular add-ons with
**no core edits**.

## Just want to play?

➡️ **[sod-installer](https://github.com/mod-sod/sod-installer)** sets everything up in
one command: it clones the modules into your server, builds the client patch, and
installs the rune-engraving UI addon.

## The repositories

**Play**
- **[sod-installer](https://github.com/mod-sod/sod-installer)** — one-command setup
  (server modules + client patch + addon).
- **[RuneEngraver](https://github.com/mod-sod/RuneEngraver)** — the in-game
  rune-engraving panel (client addon).

**Engine & shared infrastructure**
- **[mod-rune-engraving](https://github.com/mod-sod/mod-rune-engraving)** — the
  class-agnostic rune **engraving engine** (the mechanism; ships no runes itself).
- **[mod-sod-world](https://github.com/mod-sod/mod-sod-world)** — shared **world
  content** (the Awakened Lich encounter and the objects that summon it).
- **[sod-client](https://github.com/mod-sod/sod-client)** — the **client-patch
  pipeline**: consolidates every module's items + spells into one DBC patch.

**Class content modules**
- **[mod-sod-mage](https://github.com/mod-sod/mod-sod-mage)** — the **reference
  module** (Mage runes/spells); the others mirror its structure.
- **mod-sod-** [warrior](https://github.com/mod-sod/mod-sod-warrior) ·
  [paladin](https://github.com/mod-sod/mod-sod-paladin) ·
  [hunter](https://github.com/mod-sod/mod-sod-hunter) ·
  [rogue](https://github.com/mod-sod/mod-sod-rogue) ·
  [priest](https://github.com/mod-sod/mod-sod-priest) ·
  [deathknight](https://github.com/mod-sod/mod-sod-deathknight) ·
  [shaman](https://github.com/mod-sod/mod-sod-shaman) ·
  [warlock](https://github.com/mod-sod/mod-sod-warlock) ·
  [druid](https://github.com/mod-sod/mod-sod-druid) — per-class modules (skeletons
  today; **contributions welcome**).

**Contributing**
- **[sod-class-templates](https://github.com/mod-sod/sod-class-templates)** —
  copy-paste templates for adding a spell, rune, or item to a class module.

## How it fits together

The **3.3.5a client** can't be taught brand-new spells at runtime, so each ability is
two halves that stay in sync: server-side data + scripts (in a module), and a
**client patch** that lets the client render it (built by `sod-client`). Runes are an
**optional** acquisition layer — a content module works on its own (spells via GM
`.learn`); install `mod-rune-engraving` to earn them as engravable runes instead.

## Getting started

- **Play:** → [sod-installer](https://github.com/mod-sod/sod-installer).
- **Contribute content:** start in
  [sod-class-templates](https://github.com/mod-sod/sod-class-templates), then follow
  the target module's `CONTRIBUTING.md`.
