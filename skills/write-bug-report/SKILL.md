---
name: write-bug-report
description: >-
  Write a complete BUG-NN entry the moment you find a bug during a QA session
  so developers understand it immediately and the owner can weigh its impact.
  Afterwards only amend that same entry rather than rewriting it.
---

# Write a bug report

Part of [test-session](../test-session/SKILL.md)—open that first if you came here directly. You own this phase. Rules for every phase: [session-rules.md](../test-session/references/session-rules.md).

You are here when you find a bug during a session or evidence review. Next: return to the phase you were in. What counts as a bug: Yanqing Cheng's definition in [what-is-testing](../what-is-testing/SKILL.md).

## Route what you notice

You do not need permission to raise a surprise. Log every surprise in `notes.md` with its evidence, then route it:

- An in-scope product problem becomes a `BUG-NN` entry (or `question: intended?`), or appends to an existing entry.
- An out-of-scope product problem goes into the noticed-but-out-of-scope list, with no `BUG-NN`.
- A problem in these skills or your test tools is a bug in that project, with its own prefixed entry (see `BUG-NN` in [glossary.md](../test-session/references/glossary.md)).

## Steps

1. **Write the entry when you find the bug.**
   - Write it once, in full, in the `Bugs` section of `notes.md` (template: [notes-template.md](../run-test-session/references/notes-template.md)), using the format below.
   - Number it following `BUG-NN` in [glossary.md](../test-session/references/glossary.md).
   - Keep one bug per entry.
   - In a short session, a brief entry (title, steps, evidence) at first find is fine; complete it in place before writing the report.
2. **Distil to the shortest reproduction steps** and try quick variations (another place, input, or setting) in proportion to uncertainty, impact, safety, and remaining time. State clearly what remains unknown.
3. **Name the violated oracle** (FEW HICCUPPS in [technique-menu.md](../exploratory-testing-techniques/references/technique-menu.md)). An observation with no violated oracle belongs in oddities/problem areas, not bugs.
4. **Attach evidence, timestamp, and confirmation status** per step 9 of [run-test-session](../run-test-session/SKILL.md): mark it `reproduced` (after proving it twice through a second mechanism or out-of-band oracle), `observed`, `inferred`, or `unverified`.
5. **Keep observations first and hypotheses labelled.** Narrow conditions through the product's own interface; inspect source or logs only as allowed by [actor-rules.md](../test-session/references/actor-rules.md). Label every causal hypothesis with its evidence and confidence. Never edit product code.
6. **Rate severity by harm to people or agents**, not by how hard it was to find. Priority belongs to the manager. State harm in plain words first, severity label second (scale below).
   - Every `HIGH` or `CRITICAL` bug must name who it hurts from the project's who-matters list. If it hurts someone missing from the list, update the list per "Who matters" in [session-rules.md](../test-session/references/session-rules.md). If you cannot name who is hurt, reconsider the severity.
7. **Keep the entry current** as you learn (new evidence, wider reach, answers, clearer title or severity). Whenever you change what an entry claims, add a dated amendment line stating what changed and why. The report pulls from these current entries.
8. **Follow through until understood and fairly weighed** (impact and priority): answer follow-up questions, add evidence, and re-test if asked. The shipping decision stays with the manager. This is bug advocacy (RIMGEA, Cem Kaner).

## Reference

### Entry format

```text
BUG-NN: <one sentence: what triggers it, what fails, and what that means for the user or agent>
- Starting conditions: <account, data, target settings, URL/command, build; for a skill, document, or process bug: which one, its version, and the section or step>
- Steps (shortest that reproduce it): 1. ... 2. ... 3. ... (exact inputs; for a reading target: exact quotation and what following it led to)
- What happened: <exact text, state, or output>
- What should happen: <what a reasonable actor or requirement expects, and why>
- Violated oracle: <FEW HICCUPPS oracle(s) and what it is inconsistent with>
- Actor: <who hits or triggers it and by what real means — see actor-rules.md; "anyone who views or fetches it" when no input is needed>
- Who it hurts and how badly: <in plain words: which people or agents from who-matters, what they lose or risk, how often; then CRITICAL | HIGH | MEDIUM | LOW | "question: intended?">
- How often & status: <every time | N of M tries | seen once> · <reproduced (second mechanism / out-of-band oracle) | observed | inferred | unverified>
- Evidence: shots/NN-<slug>.png; video/rec-NN.mp4 @ mm:ss; notes @ HH:MM (or exact command + output / out-of-band check)
```

Example title: "Saving a profile with a 300-character name wipes the whole form, so the user loses everything they typed."

### Severity scale

Default scale (house rules or the manager may replace it). Always pair the label with plain-word impact, who is affected, how often, and your confidence.

- **CRITICAL:** serious data loss, serious security or money risk, a core flow blocked, or exhausting memory/resources that the host or other users depend on. (Rate a smaller resource leak by harm and growth rate like any other bug.)
- **HIGH:** a core flow badly hurt for many users, with a painful workaround or none.
- **MEDIUM:** a real problem with a reasonable workaround, or affecting fewer users.
- **LOW:** minor or cosmetic.
- **`question: intended?`:** behaviour that may be a deliberate design choice.

Severity informs optional report status colours but never sets them mechanically (see "Status colour" in [write-test-report](../write-test-report/SKILL.md)).
