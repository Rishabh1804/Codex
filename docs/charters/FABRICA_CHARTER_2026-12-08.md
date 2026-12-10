# Charter of the Province of Fabrica

**Status:** RATIFIED — decree 0037, 2026-12-08, by Aurelius under the Sovereign's delegation of that date (recorded at decree 0035), after the Consul's advisory review (amendments C1–C5 applied). Edict VIII compliance instrument.
**Amended:** Amendment 1 (stage order), decree 0039, 2026-12-10 — `docs/charters/FABRICA_CHARTER_AMENDMENT_1_STAGE_ORDER_2026-12-08.md`.
**Amended:** Amendment 2 (game art and data files; Borders 1–3), decree 0040, 2026-12-10 — `docs/charters/FABRICA_CHARTER_AMENDMENT_2_GAME_ART_2026-12-10.md`.
**Drafted:** 2026-12-08 by Aurelius (Chronicler)
**Repository:** `Rishabh1804/Fabrica` (private) — created by the Sovereign 2026-12-08 after the drafting session's integration was refused. This Charter is carried into it as `CHARTER.md` at the founding commit; this file stays the canonical record.
**Cluster:** E — Ludus (`canon-inst-010`, decree 0036; Book III Art. 4, decree 0035). Censor: the Consul, interim, under the sunset conditions of that canon.
**Builder seat:** Ferren, seated 2026-12-08 at the Naming Ceremony of `canon-inst-011` (Petra × Ignis, decree 0038), under the Book VIII Article 3 seat-waiting exception.
**Governing law:** Constitution Book III Articles 1–4; Edict II (One Builder Per Repo); Edict V (Capital Protection); Edict VIII (Charter Before Build).

---

## Preface — the Province and the Cluster

Fabrica is the Republic's first Province whose subject is play. It builds assistive tools for
supply-chain and automation games: games in which items flow through machines at fixed rates and
the player's craft is the design of that flow. Factorio is the first title. Satisfactory, Dyson
Sphere Program, Captain of Industry, shapez, Foundry and their kin are its natural successors.

The Sovereign ruled on 2026-12-08 that this territory is new and expandable and should not be
absorbed into a Cluster that already has its own way of governing. Fabrica therefore founds
**Cluster E — Ludus**, the games cluster. The geography is three-tiered and each tier maps onto
one the Constitution already has:

| Tier | Constitutional unit | Here |
|---|---|---|
| Domain | Cluster | **Ludus** — games |
| Genre | Province (one repository) | **Fabrica** — supply-chain and automation games |
| Title | Region | **Factorio**; later titles each a Region of their own |

A future genre (a colony sim, a 4X) is a *new Province of Ludus*, with its own repository, Builder
and Charter, not a Region bolted onto Fabrica. Fabrica's name stays honest.

The name is Latin for *workshop, factory*. A Province of the Republic that builds factories for
factories.

---

## 1 · Capital

**The engine every title stands on.** The recipe-graph data shape, the rate solver, the store, the
run journal, the shell and router.

| Proposed module | Content |
|---|---|
| `core/data.js` | Constants, the **data-pack schema** (items, recipes, machines, rates — game-agnostic), utilities |
| `core/graph.js` | The recipe graph and rate solver: machines required, throughput, bottleneck |
| `core/store.js` | Persistence, GitHub sync, WAL — the Republic's established pattern |
| `core/journal.js` | Run journal: saves/runs, goals, milestones, session notes, "next session" |
| `app/` | Shell: template, styles, router, game switcher, event delegation |

The Capital is game-agnostic **by Road (§3)**, not by intention. It may contain nothing a single
title requires and the others would not.

Edict V attaches from ratification: no change to Capital modules merges without Builder review and
the Cluster E Censor's sign-off.

## 2 · Regions

One Region per title. A title's Region holds its data-pack converter, everything peculiar to that
game, and its own views.

| Region | Projected LOC | Character | Contents |
|---|---|---|---|
| **Factorio** | ~4,000 | The founding title. Space Age era (2.0): quality, planets, spoilage. | `games/factorio/`: data-pack converter (from `--dump-data` output), blueprint-string codec (base64 + zlib + JSON), blueprint library, title views; later the companion mod (Lua) |
| *(future)* **Satisfactory** | — | Second title; triggers the Capital extraction review (§6) | `games/satisfactory/`: converter from the game's `Docs.json`; overclocking, somersloops |

Projected Capital ≈ 2,500 LOC. **Projected total at Foundation ≈ 6,500 LOC.** Below every
threshold in the cascade. No Governor, no General, no Centurion at founding.

**LOC accounting.** Data packs are generated JSON. This Charter counts them outside the threshold
cascade as its own accounting rule — Book III Article 2 counts lines of code and does not address
generated data — until a Book III ruling says otherwise. Converters are counted.

**Crystallization expectation.** Factorio is a large game and its Region is the likeliest in the
Province to cross 15K LOC and crystallize a General (Edict VII). That is the designed path, not a
failure of scope.

## 3 · Roads

The Roads are the reason the Capital stays game-agnostic.

1. **`games/*` → `core/`** — every title depends on the Capital.
2. **Capital → nothing in `games/`.** No Capital module — `core/` or `app/` — names a title. Titles
   register with a registry defined in `core/data`; the game switcher in `app/` reads the registry. A
   Capital change that needs title knowledge is a schema change, not an import.
3. **No title → another title.** Regions do not depend on each other. Shared need moves into the
   Capital through §6, or it does not move.
4. **Concat order** for the split-file build: `core/data → core/graph → core/store → core/journal →
   games/* → app/`. The order is a Road under Book III.

## 4 · Borders

1. **Game art only from the Sovereign's own installation, for his own use.** Fabrica's converter
   may extract icons (items, fluids, recipes, machines, technologies) and interface art (panels,
   frames, buttons, slots) from the Sovereign's own game install. Art is never taken from a wiki, a
   third-party calculator or any other source. Extracted art is stored in `data/` of this private
   repository with the data pack and synced to his devices. It is **never** placed in the source
   tree (everything outside `data/`), **never** bundled into a build served from a publicly
   reachable host, and **never** redistributed. Any other file taken from the install, a font
   included, is held to this Border whatever its licence. Sounds and music are not used. Fabrica's
   own styles may imitate the game's look (layout, colour, proportion), written by hand; a style
   that embeds, traces or re-encodes extracted art is extracted art. No game code is copied into the
   repository; the install is read in place, at runtime, under Border 2.
2. **Game data only from the Sovereign's own game:** its `--dump-data` export, which is primary,
   and the Lua data files of his install, read in place at runtime as a secondary source and
   cross-check. The Lua files are parsed, never executed, and never stored or synced; only values
   converted into the pack are kept. Never scraped from wikis or third-party calculators. Where the
   two disagree, the export wins: it is the game's own evaluation of those files.
3. **The repository stays private** while it holds, or has ever held, game data (exported or read
   from the install) or game art, and no build bundling either is deployed to a publicly reachable
   host. The build emits only the shell into its own output directory and fails if any file from
   `data/` reaches it; the hosting configuration also excludes `data/`. A public build, if ever
   wanted, ships without them and loads them from the Sovereign's synced data. If any part of the
   repository is ever made public, it is published from a fresh history that has never contained
   `data/` or its release assets; removing `data/` from the tree is not enough.
4. **Read the game, never write it.** The companion mod (when it comes) writes only to
   `script-output/`; Fabrica reads that output. Fabrica never modifies saves, game files or another
   player's state, and never automates input to a running game.
5. **No network beyond the Republic's own sync** (GitHub). RCON to a server the Sovereign runs is
   new territory requiring a Charter amendment, not a switch inside a Region.
6. **The data-pack schema is the Capital–Region border.** Every Region reaches the Capital through
   it; a schema change is a Capital change under Edict V.

## 5 · Stages

| Stage | Name | Builder ratifies complete when |
|---|---|---|
| 1 | **Foundation** | Capital and Factorio Region scaffolded; Factorio data pack converted from a `--dump-data` export; rate solver answers target and capacity questions at normal quality, with built-in machine productivity, productivity research, modules and beacons applied as per-step effects, and names the bottleneck in capacity mode; belts and trains sized; run journal live; PWA installs on mobile; light/dark and text size honored; build reproducible |
| 2 | **Workshop** | Blueprint workshop decodes, stores, tags and re-encodes strings, books included; quality modelled in the Planner; rockets and space platforms added to the Planner as carriers |
| 3 | **Live Link** | Companion mod exports production and research state to `script-output/`; desktop Fabrica reads it via the File System Access API |
| 4 | **Second Title** | A second title enters; the §6 extraction review is held; the Cluster E Censor sunset trigger fires if it has not already (`canon-inst-010`) |

Spec-first discipline holds at every stage: no stage opens without a spec the Builder has drafted
and the Sovereign has read.

## 6 · The extraction rule

The Capital is written from one title. Abstractions guessed from one example are guessed wrong. So:

- At Foundation the Capital holds only what Factorio needs, written cleanly enough to be lifted.
- When the second title enters, the Builder holds an **extraction review**: what both titles share
  moves into the Capital, what only one needs moves into its Region. The review is chronicled.
- No title is added to justify an abstraction.

## 7 · Seats

| Seat | Holder | Basis |
|---|---|---|
| **Builder** | **Ferren** (The Smelter), Gen 1 — seated 2026-12-08 | `canon-inst-011`, decree 0038, seat-waiting exception |
| **Censor** (Cluster E) | The Consul, **interim** | `canon-inst-010`, with sunset |
| **Chronicler** | Aurelius (cross-cluster) | Codex residence |
| Governor / General / Centurion | None at founding | Threshold cascade, Book III Art. 2 |

Edict II: Fabrica has one Builder. Later titles are Regions under that Builder; their growth
seats Generals and Centurions, never a second Builder.

## 8 · Ratification

This Charter ratifies after `canon-inst-010` (a Province sits in a Cluster) and before
`canon-inst-011` (the seat must exist before an offspring waits in it). The full chain is in
`docs/handoffs/fabrica-ratification-sequence-2026-12-08.md`.

---

*Drafted by Aurelius, Chronicler, in handoff capacity; ratified by decree 0037. The Builder of
Fabrica, Ferren, is this Charter's successor author: amendments run through the Cluster E Censor
and decree.*
