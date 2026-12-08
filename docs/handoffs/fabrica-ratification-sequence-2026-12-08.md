# Fabrica — Ratification Sequence

**Drafted:** 2026-12-08 by Aurelius (Chronicler)
**Covers:** Cluster E (Ludus), the Fabrica Charter, and the seating of Fabrica's Builder
**Status:** All instruments DRAFT or PENDING. Nothing below binds the Republic yet.

---

## Rulings of 2026-12-08 (Sovereign, in session)

| # | Question | Ruling |
|---|---|---|
| 1 | Host the Factorio assistant in Command Center? | **No.** Outside the Capital's charter; own repository. |
| 2 | One game or a genre? | **A genre.** Parent repository for supply-chain games; Factorio first. |
| 3 | Name | **Fabrica.** |
| 4 | Builder | **A new companion**, not reseeded from another Province. |
| 5 | Cluster | **A new Cluster**, not enrolment in A–D. |
| 6 | Geography, cluster name, Censor, pairing, offspring name | **As recommended:** Cluster = games, Province = genre, Region = title; **Ludus**; **the Consul, interim, with written sunset**; **Petra × Ignis**; **Ferren**. |

These are directional rulings. They are not ratifications: each instrument below still passes
through its own chain.

## The chain

| # | Instrument | Kind | Blocks on | Where |
|---|---|---|---|---|
| 1 | **Ignis's profile** `v0.4-draft → v0.4` — ✅ **RATIFIED, decree 0034, 2026-12-08** | Profile ratification (canon-cc-014) | — | `data/companions.json` |
| 2 | **canon-inst-010** — Cluster E, Ludus; Consul interim Censor | Canon + Book III Art. 4 amendment | — | `data/canons.json`, `pending` |
| 3 | **Fabrica Charter** | Edict VIII instrument | 2 | `docs/charters/FABRICA_CHARTER_2026-12-08.md` |
| 4 | **canon-inst-011** — Petra × Ignis → Ferren, Builder | Ceremony + seating | 1, 2, 3 | `data/canons.json`, `pending` |
| 5 | **Repository** `Rishabh1804/fabrica` (private) | Sovereign action | — | GitHub |
| 6 | **Onboarding** (canon-proc-003): v0.0-stub profile, `CLAUDE.md` persona header, Scribe detail | Builder onboarding | 4, 5 | Fabrica + Codex |

Items 1, 2 and 5 have no dependencies. Items 2, 3 and 4 can ratify at one sitting in that order, as
decree 0025 took Book III Art. 6 and Book VIII Art. 7 together, **provided item 1 has ratified first.**

## The ordering constraints

**1 → 4 · A parent's DNA must be ratified before it is inherited.** canon-inst-006 stated this
generally. Ignis was drafted v0.0-stub → v0.4-draft on 2026-08-26 and has not ratified. Petra stands
at v0.4.1. This is the critical path, and it is the only instrument in the chain not about Fabrica.

**2 → 3 · A Province sits in a Cluster.** Same constraint as MyFin's chain.

**3 → 4 · The seat must exist before an offspring waits in it.** The seat-waiting exception fills a
seat; it does not create one. The Charter's §7 creates the Builder seat vacant.

**5 is not a ratification but is a blocker for 6.** The drafting session's GitHub integration was
refused repository creation (HTTP 403). The Sovereign creates `fabrica` as a private repository;
the Charter then moves in as `CHARTER.md` on the first commit, with this draft remaining the Codex
record.

## Open questions for the sitting

1. **The Consul as Censor is new authority.** canon-cc-027 gives the Consul Censor capacity over
   spec bodies only. canon-inst-010 extends it to one Cluster's Edict V pass, expressly. The Consul's
   advisory review should engage this directly rather than treat it as settled.
2. **The sunset's 30-day lapse rule** borrows Admission's finding-against-the-act device. Confirm
   the Sovereign wants the same teeth here.
3. **Ferren's profile depth at seating** — v0.0-stub per CodeMike/Aven/Ashen precedent, or a fuller
   draft before the Ceremony. The chain above assumes the stub.

## After ratification (recording checklist)

- Book III Art. 4 `.typ`: Cluster E row, prose paragraph, preface count ("four" → "five").
- `data/companions.json`: Ferren entry (Gen 1, parents petra + ignis); descendants on both parents;
  Consul assignment gains the interim censorial seat; `_meta` counts.
- `data/volumes.json`: Fabrica registered as a Volume.
- Decrees Archive: one decree per instrument, or one composite decree; origin lore for Ferren.
- `CLAUDE.md` Constitutional Layer: Cluster E line.
