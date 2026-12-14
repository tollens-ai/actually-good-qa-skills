# Technique menu

Lookup table for [exploratory-testing-techniques](../SKILL.md). Full definitions and author attributions live in [heuristics.md](heuristics.md).

## By moment

Locate a section with `rg -n '^## Part' references/heuristics.md` (or search for `## Part`) and read only the Parts that fit your moment—avoid loading the whole file by default.

| Moment | Read in [heuristics.md](heuristics.md) |
|---|---|
| Chartering | Part 1 (oracles), Part 2 (coverage), Part 3 (tours); add Part 4 for input-heavy targets, Part 6 for a change, Part 9 for context or mobile |
| Stuck mid-session | Part 11 (wisdom), then Part 3, Part 4, or Part 5 for whatever you have not varied yet |
| Errors seen | Part 7 (error handling) |
| Bug found, reporting | Part 8 (bug advocacy) |
| Prioritising what to test next | Part 10 (techniques reference: SLIME, DUFFSSCRA) |
| Session structure (SBTM detail) | Part 12 (session-based test management) |
| Quick sweeps (security, performance, accessibility, i18n, state) | Part 13 (rapid application-level) |
| Looking up a mnemonic | Quick Reference: Mnemonic Index |

## Consistency oracles: FEW HICCUPPS (quick lookup)

Michael Bolton and James Bach's heuristics. A product may have a bug when it is inconsistent with any of these (or, for *Familiar problems*, when it matches one):

| Oracle | Inconsistent with |
|---|---|
| **F**amiliar problems | (matches) a failure pattern you have seen before |
| **E**xplainability | a sensible explanation for why it behaved that way |
| **W**orld | real-world or domain facts |
| **H**istory | earlier versions, with no intended and communicated change |
| **I**mage | the maker's desired image (typos, broken layout, leaked internals) |
| **C**omparable products | how peer products handle the same thing |
| **C**laims | labels, tooltips, help text, docs, or marketing |
| **U**ser expectations | what a reasonable human or agent user would expect |
| **P**roduct | the same operation elsewhere in the same product |
| **P**urpose | what the feature is actually for, even when it technically works |
| **S**tandards and statutes | relevant standards, accessibility guidelines, contracts, or law |

## Techniques by need

Treat these as lenses chosen for this target's risks, not a quota.

| Need | Reach for |
|---|---|
| Recognise a problem (oracles) | FEW HICCUPPS (table above); in each bug, state plainly what the product is inconsistent with |
| Decide what to cover | SFDIPOT (product areas); CRUSSPIC STMPL (quality attributes); RCRCRC (after a change); W5HE / MIDTESTD (before starting) |
| Move through the product | FCC CUTS VIDS tours: Feature, Complexity, Claims, Configuration, User, Testability, Scenario, Variability, Interoperability, Data, Structure |
| Break it | Kaner attacks: Long Name, Special Characters, Boundary Value, Invalid Type, Null or Empty, Overload, Interruption, Sequence; plus Part 5 data-type attack cheat sheet (string, numeric, date/time, file/path) |
| Choose values | Goldilocks, Zero-One-Many (ZOM), CRUD (+ Dependencies), BME, Boundaries, Some/None/All, Sequences, Count, Sorting, Input Method Variations, Configurations, State Analysis, Map Making |
| Stress and resilience | Multi-User/Concurrency, Interruptions, Starvation, Flood; FIBLOTS/IVECTRAS for performance (gate anything risky per [session-rules.md](../../test-session/references/session-rules.md)) |
| Judge error handling | FAILURE (Ben Simo): Functional, Appropriate, Impact, Log, UI, Recovery, Emotions |
| Mobile | I SLICED UP FUN (Jonathan Kohl) |
| Prioritise order | SLIME, DUFFSSCRA (prompts to consider, not an ordering mandate—see the pack note beside SLIME); "Bugs Cluster" (found one, dig nearby) |
| Quick sweeps | Part 13 rapid questions: security, performance, accessibility, i18n, concurrency & state |

## Charter format (SBTM, James and Jon Bach)

> "Explore [target], with [resources, data, or tools], to discover [information about risks]."

## RIMGEA (Cem Kaner)

Use Kaner's RIMGEA for bug advocacy: **R**eplicate, **I**solate, **M**aximise, **G**eneralise, **E**xternalise, **A**nd say it neutrally. Pack rule: when you *Maximise*, show the real worst-case impact honestly—never exaggerate.
