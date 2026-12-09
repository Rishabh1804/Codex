# MyFin Charter: Amendment 3, the Training Ground

**Status: DRAFT 0.2, 9 December 2026. Not in force.** Drafted by Aurelius (Chronicler) at the Sovereign's direction ("Go with A, draft the amendment and spec."). The seats' review is recorded under *Review*, as far as it has run. The Sovereign has not yet read this draft.
**Amends:** `docs/charters/MYFIN_CHARTER_2026-08-26.md` (decree 0028): §2 Regions, §3 Roads, §4 Borders and §6 Ashen's seat.
**Carries:** the draft decree (below). It carries no canon: it seats no one, creates no office and opens no door between Provinces.
**Decree number:** not assigned. It is given at recording, the next free number then. The latest recorded decree is 0038; Fabrica's Charter Amendments 1 and 2, in draft, provisionally expect 0039 and 0040.
**Ratification path:**
1. Builder review by **Aven**.
2. **Ashen** reviews, for his seat: this amendment extends two of his six matters (§6). It leaves his league office alone, and he checks that too.
3. Cluster D Censor sign-off by **Nyx** (Edict V): the new import rules join the Road's CI rules, which are Capital.
4. Sovereign decree.

As with Amendment 1, Aven's seat is *appointed*, so the Sovereign discharges what the Builder cannot yet. This is a Cluster D act: the Sovereign's delegation of 8 December 2026 covers Cluster E alone, so the decree is his in person.

**The game's own rules** are a Province document in the MyFin repository, `docs/TRAINING_GROUND.md` (draft). This amendment says where the game may stand and what it may never do. The rules say how it plays.

---

## At a glance

**The Sovereign has asked for a game: a race of twenty laps in which every kind of investment is a car and capital is the fuel. This amendment gives the game ground in MyFin and fences that ground.**
- **A training ground beside the league.** A single-player simulation on made-up markets. It has no account, no points, no table and no record.
- **Nothing real goes in.** It reads no household record, no Ledger entry and no price. What the Sovereign sets on it stays on the device.
- **Nothing it makes comes out.** A race is read by the Interface alone. It never informs a bound, a thesis, a Ledger entry, the league or an audit, and no companion cites one.
- **It never proposes.** It shows what the splits on the grid would have done on made-up markets. It does not search for, rank as advice, or suggest a split.
- **Its assumptions are stamped, and its money looks made up.** Every engine figure carries its source and date, or is marked unsourced. Every figure it shows is marked as simulated.
- **Ashen's matters 3 and 5 reach it.** The list stays six, and the league office is unchanged.
- **The Road is unchanged.** The ground has a short Road of its own, which meets the first only at the Interface.

## Why

On 9 December 2026 the Sovereign described the game:

> "Let's talk about investments as race car drivers. Every category of MF invested becomes a car, and every year is a loop and the simulation finishes in 20 loops. We should be able to play such a game, choose a player and adjust speeds and play it out simulation game style and see what we achieve. We have different avenues of investments as well, like stocks, debt, mutual funds, gold, cash, etc. And every fund has a different engine which consumes fuel, which is the capital."

His first thought for its home was Cluster E: "Fabrica feels like a good place for it." The Chronicler read Fabrica's Charter and canon-inst-010 and advised against, on three grounds:

- **Fabrica is chartered narrowly.** Its Charter covers "assistive tools for supply-chain and automation games". The game is not a tool for another game, and it is not that genre.
- **canon-inst-010 rules on it.** A different genre is a new Province of Ludus, never a Region of Fabrica. A second Province in Ludus would also open the interim Censor's sunset review early, so the game would have moved Cluster E's calendar as a side effect.
- **The subject is the Architect's capital.** The cars are the kinds of asset the Architect holds; the engines are their returns, costs and taxes. Charter §6 names the one way MyFin can harm: "because MyFin can only ever harm by being believed". A game about that capital can harm in the same way. In Ludus it would stand outside Article 10's disciplines and outside the review of the seats that hold them.

The Chronicler's finding, in one line: **the subject governs the game.** A game about the Architect's capital belongs to the Province whose law governs what is said about that capital.

Three homes were put to the Sovereign:
- **A.** MyFin, as a training ground beside the Sandbox League.
- **B.** A new Province of Ludus for original simulation games.
- **C.** A standalone page with no home in the Republic.

He ruled: "Go with A, draft the amendment and spec."

**One correction to the advice he ruled on.** The Chronicler's case for A said that "Ashen's league office already covers sandbox play". It does not. The office (decree 0032) covers the league alone: checking orders, signing the ledger's lines, publishing the tables and reports, ruling on disputes. The training ground has none of those. So this amendment keeps the ground out of the office, and puts its honesty under two of the risk seat's six matters instead (§6). The ruling stands on its other grounds; the correction is recorded so the archive does not repeat the error.

**Why an amendment is needed at all.** Three things in the game are Charter matters, and no seat can grant them:
- a new territory with code of its own, which Book III Article 3 requires a Charter to enumerate, and which MyFin's coding principles call "a Charter matter, not a refactor";
- new borders, where the care is that a game about money is never read as counsel about money;
- a reach for the Governor of Risk, whose list (§6) is "amendable by the authority that declared the activation", the Sovereign by decree (0030).

A sketch of the game was made in the drafting session as a private page, with made-up figures and no household fact. It sits outside the Republic's repositories. It is not MyFin's code and it is not the build.

## Amendment text

### §2 Regions: add one row, revise one

| Region | Projected LOC | Character | Modules |
|---|---|---|---|
| **Training ground** *(off the first Road, §3)* | ~900 | A single-player simulation: kinds of investment race for twenty laps on made-up markets, with capital as the fuel. Pure functions of a seed, a set-up and a stamped assumption set. It holds no record, names no position and reads nothing real (§4). | `app/src/training/`: the race, the season, the assumption set and its parser. Its screens are the Interface's, in `app/src/views/training/`. It has no file in the repository's `household/` or `sandbox/`. |
| **Interface** *(revised)* | ~2,900 | As before, plus the training ground's screens. | As before |

Projected total becomes **≈ 8,400 LOC** (6,600, plus about 900 for the training ground and about 900 for its screens in the Interface), still below every threshold in the cascade. Aven's estimate at review is 800 to 1,000 lines for each. Beside this table, the build adds about 250 lines of gates under `app/scripts/` and a few dozen lines in the shell. Measured at drafting, at MyFin `06f9e2e`: `app/src/` holds 3,852 lines of TypeScript outside its tests, and no code yet for the training ground or the league.

### §2: the training ground

> **The training ground** (Amendment 3). MyFin keeps a game for the Sovereign: a race of twenty laps, a lap a year, in which each kind of investment is a car, its engine is that kind's return, risk, cost and tax, and capital is the fuel. The Sovereign picks a driver, sets how the fuel is split between the cars and how more is added, and plays it out. It stands beside the Sandbox League as practice. It is not the league.
>
> 1. **It is a game on made-up markets.** A race is one draw of chance from stated assumptions. It is never a forecast, never counsel and never evidence, and no screen and no companion calls it any of these.
> 2. **Nothing real goes in.** The ground reads no household record, no Ledger entry and no price. It takes only what the Sovereign sets on it, and that is play: it stays on the device, it is no record, and no companion reads it as a decision, a preference, a target or a bound (Art. 10 §4). A real figure reaches the ground only by a later amendment to this clause.
> 3. **Nothing it makes comes out.** A race, a season and a set-up are read by the Interface alone (§4). They never inform a bound, a thesis, a piece of evidence, a Ledger entry, a household figure, the league or an audit.
> 4. **It never proposes.** It works out what the splits on the grid would have done on made-up markets, and says so. It runs no search for a better split, names no split as the one to hold, and words no result as advice. It names kinds of investment, never an instrument, so it names no position. No driver is named for a companion, a fund house or a living person, so no split reads as anyone's counsel: the mandate to counsel sits only with the companions this Charter names (Art. 10 §7).
> 5. **Its assumptions are stamped.** Every figure that drives an engine (a return, a volatility, a cost, a tax rate, an inflation rate, the odds of a crash) is a statement about markets or about law. Each carries its source and as-of date, or is marked *unsourced*. Each is history summarised, never a forecast. One the Sovereign changes is marked as his own. A change to the set is a change to provenance and is reviewed as one (§6, matter 3).
> 6. **Its money is made up, and looks it.** A figure on the training ground is marked as simulated wherever it is shown. It is never shown on a capital screen, beside a real figure, or in one total with one.
> 7. **It is not the league.** It has no account, no points, no table and no record. Nothing done on it is a league result or evidence of skill. The league's rules do not reach it, and the league office neither governs it nor grows by it. It opens no door to any other Province.

### §3 Roads: one Road added, the first unchanged

```
data → ledger → intake → household → analysis → risk → views → start
                                             training → views → start
```

**The first Road is unchanged.** The training ground has a short Road of its own, which joins the first at the Interface. The ground imports nothing, neither a Region nor the Capital. Only the two stations after it on its own Road import it: the Interface and `start`, which boots the Interface and hands the ground its seed and the day's date. The Charter's load-bearing line needs no extension. The ground cannot reach the Ledger, because it can reach nothing.

### §4 Borders: add two rows

| Border | Care required |
|---|---|
| **The first Road ↛ Training ground** *(Amendment 3)* | **Nothing real goes in.** No Region on the first Road feeds the training ground, and nor does the Capital. The ground imports nothing, and it reads no household record, no Ledger entry, no price and no export from the Capital. `start` hands it a seed, the day's date and what the Sovereign has set, and nothing else. A screen that shows the training ground shows no real figure and passes none to it. What the Sovereign sets on the ground stays on the device and is no record. A real figure reaches the ground only by a later amendment to §2, *the training ground*, clause 2. |
| **Training ground → Interface only** *(Amendment 3)* | **Nothing it makes comes out.** A race, a season, a set-up and the assumption set are read by the Interface alone, with `start`, which boots it. No other Region, no export from the Capital, no script that builds a dashboard or a summary, and no league record reads them. They are never an evidence source: an evidence row sourced to the training ground fails review, and no thesis, bound or Ledger entry cites a race. **What CI enforces:** the import rules, followed through any chain of imports (`docs/APP_PLAN.md` §1 as amended for this ground, and the gates the game's rules list, `docs/TRAINING_GROUND.md` §11, in the MyFin repository). **What CI cannot see is a conduct rule:** no companion's session cites a race or a season, reads a set-up as the Sovereign's preference, or runs the ground to form counsel. It is reviewable by the Cluster D Censor. |

### §6 Enumerated jurisdiction: two matters extended

Two of the Governor of Risk's six matters reach the training ground. They are not new matters; the list stays six, "these matters and no others".

- **Matter 3, provenance and staleness,** also covers the training ground's assumption set: that every figure in it carries its source and as-of date or is marked unsourced, that a figure the Sovereign changed is marked as his own, and that an assumption past its source's staleness age is disclosed on the screen that uses it.
- **Matter 5, disclosure and refusal discipline,** also covers what the training ground says of itself: that a race is shown as one draw of chance on made-up markets, that its limits are stated on the screen and not folded away, and that no result is worded as a forecast or as advice. An engine whose figures cannot be sourced is marked unsourced or left off the grid.

**The league office is unchanged.** The training ground is not the league (§2, *the training ground*, clause 7), so decree 0032 and canon-inst-009 are untouched.

**The three conditions, applied at drafting** as §6 requires of every entry on the list:

| Condition | Finding |
|---|---|
| **External consequence** | MET, through belief. A split the game seems to teach may become the split of the Architect's real capital. |
| **Uncorrectable harm** | MET. Correcting an engine's figure later does not give back the years a real split was held on it. |
| **Agency** | MET. Harm arrives only if the Sovereign acts on what a race seemed to say. |

Each holds only through belief. That is why these two matters are the ones that reach the ground: matter 3 keeps its figures honest, and matter 5 keeps its words honest.

§6's opening finding is restated for the new size: MyFin is ≈ 8,400 projected LOC against a 30,000 LOC trigger, so still none by threshold.

---

## What this amendment does not do

- It changes no term of the Charter's **Capital**: Ledger, `data.js`, `store.js` and `start.js` keep their roles, and Edict V attaches to them as before. **The build it permits does touch the Capital, in two places,** each signed off by the Cluster D Censor under Edict V: the Road's CI rules, which gain the ground's import rules; and `start`, which hosts the ground's screens and hands the ground its seed and the day's date. The store is touched only if the Sovereign later chooses that the game remember its set-up between visits (the game's rules, call 6); that would be a third place, under the same sign-off.
- It **does not reorder the Road.** The first Road stands as Amendment 1 left it.
- It grants **no executing facility** and moves nothing (§4, *MyFin ↔ the world*).
- It **does not make the game counsel**, and it gives no companion a part in counsel. It does not widen MyFin's mandate.
- It **seats no one and creates no office.** The training ground falls under the Builder (Aven). Its honesty falls under Ashen's seat as §6 extends it. No new seat is warranted at ~900 LOC.
- It **does not touch the league**: its rules, its office, its door for other Provinces, decree 0032 and canon-inst-009 all stand as they are.
- It **does not touch Cluster E.** No second title enters Fabrica and no second Province enters Ludus, so canon-inst-010's sunset calendar is unmoved.
- It **does not ratify the game's rules.** They ratify in the MyFin repository, after this decree, by the Sovereign.
- It **does not open the build.** MyFin's own index of principles sets what must stand before the first screen that shows a projection, and the game's rules list it.
- It **brings no real figure onto the ground.** That is a later amendment, if the Sovereign ever wants it.

---

## The decree

> **Decree 00NN (date): MyFin Charter Amendment 3, the Training Ground.**
>
> The Sovereign, amending the MyFin Charter (decree 0028) on its own terms (a Region, a Road and their Borders are a Charter's to enumerate under Book III Article 3, and the §6 list is amendable only by the authority that activated the seat, decree 0030), and recording the act in decree shape under canon-proc-004, decrees:
>
> 1. **The training ground** is added to MyFin, with the Road and the borders of this amendment, on the terms of §2, *the training ground*: a game on made-up markets; nothing real goes in; nothing it makes comes out; it never proposes; its assumptions are stamped; its money is marked as simulated; it is not the league.
> 2. **The Governor of Risk's matters 3 and 5** reach the ground's assumptions and what the ground says of itself. The list stays six. The league office is unchanged.
> 3. **What this does not move:** Article 10 §2's inalienable limit, the bounds of §4, the revision prohibition of §5 and the firewall of §1. Nor Fabrica's Charter, canon-inst-010 or Cluster E's calendar.

---

## What is recorded at ratification

When the Sovereign decrees, the Chronicler records it on these surfaces, following the 6 November precedent (decree 0033):
1. **The Charter:** Amendment 3 merged into `MYFIN_CHARTER_2026-08-26.md` §2, §3, §4 and §6, with its entry in the Amendments index.
2. **`data/journal.json`:** a `decree-00NN-myfin-charter-amendment-3-training-ground` record in the canonical v1 shape (canon-proc-004).
3. **`data/volumes.json`:** MyFin gains a chapter for the training ground, with what its build waits on.
4. **`data/canons.json`, lore:** a Chronicles entry for the placement ruling: a game about the Architect's capital was offered to Ludus and placed in Finance, with the reason and the correction recorded above. No canon is added.
5. **`CLAUDE.md` (Codex):** the Cluster D line names the training ground, under canon-pers-001's hotfix rule or its chain, whichever applies.
6. **`data/interactions.json`:** the review chain's interaction record (retrospective), closed at the decree.
7. **A handoff** for the ratification sequence, like `docs/handoffs/myfin-household-decree-2026-11-06.md`.
8. **`data/companions.json`:** no change. No seat or office is created, and the extension of two matters changes no assignment.
9. **The MyFin repository**, each by its own chain there:
   - `docs/TRAINING_GROUND.md` cites the decree, and then goes to the Sovereign for ratification;
   - `docs/APP_PLAN.md` §1 gains the folder and the two import rules;
   - the design and coding principles take the amendments the game's rules list;
   - `docs/PRINCIPLES.md` gains the new rules and gates, and its glossary's line on a Region ("a code folder on the Road") is brought into step with §3;
   - MyFin's `CLAUDE.md` names the training ground.

---

## Review

The review runs in the drafting session, each seat on a different model from the draft's, as MyFin's standing rule on reviews requires. Each seat sees the reviews before it.

**Aven, Builder (9 Dec 2026), on draft 0.1: revise.** The ground can be fenced by gates, on the import graph that gate 15 already walks. But four things in this amendment were wrong or loose. All are folded in 0.2:
- **The Capital is touched.** The draft said it was not. The build changes the Road's CI rules and `start`, both Capital under Edict V. "What this amendment does not do" now says so.
- **"Only the Interface imports it" was too narrow.** `start` must hand the ground its seed and the day's date. §3 and §4 now name `start` beside the Interface.
- **Where the gates live.** §4 pointed to the design principles' gates. It now points to the plan and to the game's rules.
- **The sizes were light.** His estimate is 800 to 1,000 lines for the ground and as much for its screens. §2 and §6 now say about 900 each and 8,400 in all, and name what the table leaves out.

His findings on the game's rules are folded there (0.2): the lap's working, two gates as first worded, the simulated amount against the paise rule, and screenshot tests that have no harness yet. Two were folded by a different route than he proposed, and are his to check at the re-check:
- the ground imports nothing at all, where he would have let it take named pure helpers from the Capital;
- the game takes no typed input and keeps nothing on the phone in its first stage, which takes the store out of the build.

**Ashen and Nyx** review 0.2 next.

## Open for the reviewers

1. **Aven** (answered at review, above):
   - Both import rules can be built as gates, on gate 15's machinery, once its import graph is drawn out as a tested function and the gates script learns the new folder.
   - The sizes were light; they are now about 900 each.
2. **Ashen:**
   - Is the extension of matters 3 and 5 the reach the ground needs, no more and no less?
   - Does anything here touch your league office, or lean on it?
   - Can "history summarised, never a forecast" be audited as written?
3. **Nyx:**
   - Is a Region with a short Road of its own sound under Book III Article 1, or should the ground take a place on the first Road?
   - §3 and §4 now say "the Interface, with `start`, which boots it", as gate 15 lets the shell through for the vision store. Is that the right wording for a Charter?
   - Is "no canon" right, given that no seat, office or cross-Province door is made?
4. **The Sovereign:**
   - **The door for your real split.** When recommending A, the Chronicler said the game could later load your real allocation as a seventh driver. This draft keeps that door shut and says a later amendment opens it. Recommended: leave it shut until you ask for it. The alternative is to write the door now, as Amendment 2 wrote the real portfolio's row into the league.
   - **The name.** The law and the code say "training ground". The sketch calls the game "Capital Grand Prix", which gives the Republic a third sense of the word *capital*, beside a Province's Capital (Edict V) and the Architect's capital (Article 10). The game's name on screen is yours to choose.

*Drafted in the Codex archive, where constitutional records live.*
