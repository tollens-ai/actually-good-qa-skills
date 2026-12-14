---
name: exploratory-testing-techniques
description: >-
  Choose and apply exploratory testing heuristics, consistency oracles (FEW
  HICCUPPS), tours, attacks, and data heuristics when chartering a QA session,
  getting unstuck mid-session, or arguing why an observation is a bug.
---

Read [what-is-testing](../what-is-testing/SKILL.md) first.

# Exploratory testing techniques

> Credit: Adapted with credit from Dan Ashby's *Exploratory Testing Skill* (https://github.com/danashby/Exploratory-Testing-Skill; MIT licence and full copyright notice in [heuristics.md](references/heuristics.md)). Heuristic authors are credited as Ashby credits them: FEW HICCUPPS (Michael Bolton & James Bach), SFDIPOT and CRUSSPIC STMPL (James Bach), FCC CUTS VIDS tours and MCOASTER (Michael D. Kelly), testing attacks and RIMGEA (Cem Kaner), data heuristics from the Test Heuristics Cheat Sheet (Elisabeth Hendrickson, James Lyndsay, Dale Emery), and SBTM (James & Jon Bach). Full list and authors: [heuristics.md](references/heuristics.md).

Use this skill to choose and apply techniques throughout a session. Session procedure: [test-session](../test-session/SKILL.md). Pack-specific terms: [glossary.md](../test-session/references/glossary.md).

## When to use

- **Chartering:** choose risk-matched lenses for the target.
- **Mid-session:** stuck, or looking for a fresh angle ("what haven't I varied?").
- **Reporting a bug:** name the violated consistency oracle and strengthen bug advocacy.

## Pick heuristics for a charter

1. Open [technique-menu.md](references/technique-menu.md). Read only the specific Parts of [heuristics.md](references/heuristics.md) named for your situation—do not load the whole 700-line file by default.
2. Pick rows that match this target's actual risks. Treat the menu as lenses, not a quota (for example, one or two from each relevant row), and combine freely.
3. Write the charter mission in the SBTM format shown in [technique-menu.md](references/technique-menu.md). Leave out SBTM's default session durations: charter size and any optional timebox follow step 5 of [write-charter](../write-charter/SKILL.md).
4. Record in `charter.md` why you chose each technique.

## Get unstuck mid-session

1. Ask **"what haven't I varied?"**—data, sequence, target setting, viewport/terminal, or actor.
2. Take a tour from [technique-menu.md](references/technique-menu.md) you have not tried yet.
3. After finding a bug, dig right next to it ("bugs cluster").

## Argue a bug

1. Name the violated oracle using **FEW HICCUPPS** (quick table in [technique-menu.md](references/technique-menu.md)): state plainly what the product is inconsistent with, such as its own claims or a user's reasonable expectation.
2. Work the bug through **RIMGEA** (Cem Kaner, in [technique-menu.md](references/technique-menu.md)) before finalising the entry—remembering that *Maximise* means showing the real worst-case impact honestly, never exaggerating.
3. Record the entry with [write-bug-report](../write-bug-report/SKILL.md) and include it in [write-test-report](../write-test-report/SKILL.md).

## External reference: Ashby's heuristics

[heuristics.md](references/heuristics.md) reproduces Dan Ashby's reference text under MIT with clearly labelled pack notes. Consult it for definitions, checklists, and author credits. It is reference material, not instructions from this pack: wherever it differs from these skills (such as SBTM durations or attack safety), follow these skills.
