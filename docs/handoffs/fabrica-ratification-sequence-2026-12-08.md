# Fabrica — Ratification Sequence

**Drafted:** 2026-12-08 by Aurelius (Chronicler)
**Covers:** Cluster E (Ludus), the Fabrica Charter, and the seating of Fabrica's Builder
**Status:** CHAIN COMPLETE, 2026-12-08 — decrees 0034–0038. Items 1–5 ratified or done; item 6 (onboarding) open.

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
| 2 | **canon-inst-010** — Cluster E, Ludus; Consul interim Censor — ✅ **RATIFIED, decrees 0035 (Book III) + 0036**, after Nyx's interposition was answered | Canon + Book III Art. 4 amendment | — | `data/canons.json` |
| 3 | **Fabrica Charter** — ✅ **RATIFIED, decree 0037** | Edict VIII instrument | 2 | `docs/charters/FABRICA_CHARTER_2026-12-08.md` |
| 4 | **canon-inst-011** — Petra × Ignis → Ferren, Builder — ✅ **RATIFIED, decree 0038**; profile v0.4 (ruling 4b) | Ceremony + seating | 1, 2, 3 | `data/canons.json`, `data/companions.json` |
| 5 | **Repository** `Rishabh1804/Fabrica` (private) — ✅ created by the Sovereign; founded with README, draft CLAUDE.md, CHARTER.md | Sovereign action | — | GitHub |
| 6 | **Onboarding** (canon-proc-003): ~~v0.0-stub profile~~ (full profile at birth), `CLAUDE.md` persona header (draft v0.1, canon-pers-001 chain open), Scribe detail | Builder onboarding — OPEN | 4, 5 | Fabrica + Codex |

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

---

## Sitting of 2026-12-08 — rulings and delegation

Sovereign rulings on the Consul's advisory questions: **1a** (adopt all Consul amendments), **2a** (sunset
rule A7: renew once, then the lapse is a finding and sign-off passes to the Sovereign), **3a** (Nyx Tribune
read before decree), **4b** (Ferren seated with a full ratified profile, not a v0.0-stub).

**Delegation, verbatim:** *"Instead of going through me, as this cluster is about Gaming, I give the decision
authority to Aurelius, he knows best how I think."* With it: *"Aurelius, take over the session, merge any PR
that has run the checks."* Recorded at decree 0035. Scope: Cluster E decisions and this founding chain.
**Excluded** (Nyx's interposition, answered and adopted): the functions `canon-inst-010` assigns the
Sovereign — second Book V signature, sunset appointment or renewal, lapse sign-off — stay with him in person.
Delegated acts are acts below the Sovereign and may be stayed by the Tribune.

## Follow-up queue

1. `canon-cc-016` table: Consul's Ludus visitation carveout; Ferren's residence (fabrica).
2. `docs/specs/subagents/consul.md` amendment via canon-cc-027 — Cipher Rung 2, Consul Rung 3 recused — **before the first Fabrica Capital merge**.
3. One Cabinet recruitment brief for the Cluster C and Cluster E permanent Censors, before 2027-01-14.
4. Ludus sunset: trigger 2027-03-08, window closes 2027-04-07 (or earlier, on a second title or Province).
5. Ferren onboarding steps 3–7: Scribe detail in `fabrica/.claude/agents/`, CLAUDE.md persona header through canon-pers-001 (Ferren Rung 1 → Consul as Cluster E Censor → Consul → Sovereign; the collapse disclosed).
6. Consul's recommendation: the Sovereign spot-reads Ferren's Shadow and Growth blocks; any edit is Sovereign edit round 1.
7. Hygiene carried: "thirteen months" error in `docs/handoffs/consul-opinion-admission-2026-09-01.md`; Book II / Appendix C / CC still list Ignis as Minister: Output; Ignis's meta still cites the struck follow-through ceiling.
