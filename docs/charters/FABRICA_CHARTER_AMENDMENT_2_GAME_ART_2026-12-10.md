# Fabrica Charter — Amendment 2: Game art and data files from the Sovereign's own install

**Status:** RATIFIED — decree 0040, 2026-12-10, by the Sovereign in person (MCQ: "Approve, and allow game UI art too"; "and code" = both), recorded by the Chronicler. Censor: the Consul (interim), v1 B1–B5 and v2 A1–A7 applied.
**Proposed by:** Ferren, Builder of Fabrica, 2026-12-08; widened 2026-12-10.
**Sovereign ruling, 2026-12-08, in person:** *"As Fabrica is a private repo and it is a personal
assistant for us, I think there shouldn't be an issue with using factorio's icon set and code to
have a better UI for the assistant."*
**Sovereign rulings, 2026-12-10, in person (MCQ):**
- (a) Amendment 2 is approved *and widened to the game's interface art*.
- (b) "And code" means **both** reading the install at runtime **and** reading the game's Lua data
  files directly.

No game code is copied into the repository.

## What changes

Charter §4, Borders 1, 2 and 3, are replaced:

> 1. **Game art only from the Sovereign's own installation, for his own use.** Fabrica's converter
>    may extract icons (items, fluids, recipes, machines, technologies) and interface art (panels,
>    frames, buttons, slots) from the Sovereign's own game install. Art is never taken from a wiki, a
>    third-party calculator or any other source. Extracted art is stored in `data/` of this private
>    repository with the data pack and synced to his devices. It is **never** placed in the source
>    tree (everything outside `data/`), **never** bundled into a build served from a publicly
>    reachable host, and **never** redistributed. Any other file taken from the install, a font
>    included, is held to this Border whatever its licence. Sounds and music are not used. Fabrica's
>    own styles may imitate the game's look (layout, colour, proportion), written by hand; a style
>    that embeds, traces or re-encodes extracted art is extracted art. No game code is copied into the
>    repository; the install is read in place, at runtime, under Border 2.
>
> 2. **Game data only from the Sovereign's own game:** its `--dump-data` export, which is primary,
>    and the Lua data files of his install, read in place at runtime as a secondary source and
>    cross-check. The Lua files are parsed, never executed, and never stored or synced; only values
>    converted into the pack are kept. Never scraped from wikis or third-party calculators. Where the
>    two disagree, the export wins: it is the game's own evaluation of those files.
>
> 3. **The repository stays private** while it holds, or has ever held, game data (exported or read
>    from the install) or game art, and no build bundling either is deployed to a publicly reachable
>    host. The build emits only the shell into its own output directory and fails if any file from
>    `data/` reaches it; the hosting configuration also excludes `data/`. A public build, if ever
>    wanted, ships without them and loads them from the Sovereign's synced data. If any part of the
>    repository is ever made public, it is published from a fresh history that has never contained
>    `data/` or its release assets; removing `data/` from the tree is not enough.

## Why

The founding Border was the Chronicler's caution, written before the Sovereign was asked. Fabrica is a
private assistant for one player. The art makes the Planner legible at a glance. The real exposure was
always publication, never possession, and the amended Borders keep publication closed. Border 2 is
widened by ruling (b): the Sovereign wants the game's own data files read directly as well as the
export. The export stays primary because it is the game's evaluation of those files.

## What does not change

Roads, Border 4 (the converter opens the install folder read-only and writes nothing there), Border 5
(no network beyond sync; fonts are self-hosted), and the extraction rule. Border 6 holds: the atlas
sits beside the pack, not inside it, but the Capital reads its index. That index, including the
interface-art regions keyed by game-agnostic roles, is declared in the data-pack schema, and its
introduction is a Capital change under Edict V like the rest of the schema.

**Censor:** the Consul (interim) signed v1 with B1–B5 (2026-12-08) and v2 with A1–A7 (2026-12-10),
all applied. Condition: the Border 3 build guard (spec §9) must exist before the first build or
Capital merge.
