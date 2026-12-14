---
name: write-test-report
description: >-
  Write and deliver a QA session's report.md after evidence review: plain-word
  opening summary, independence and ownership statements, area coverage table,
  RST three-part story, user-grouped bug list, self-review, and delivery. Never
  include code fixes.
---

# Write the test report

Part of [test-session](../test-session/SKILL.md)—open that first if you came here directly. You own this phase. Rules for every phase: [session-rules.md](../test-session/references/session-rules.md).

You are here once [review-evidence](../review-evidence/SKILL.md) is done. This report copies `Stopped because:` and `Evidence reviewed:` from `notes.md`; if either is missing, complete its phase first. Next: [session-retro](../session-retro/SKILL.md) once the report is delivered. Any later change or fix gets its own charter ([chartering-a-change.md](../write-charter/references/chartering-a-change.md)).

## The tester informs, the manager decides

The tester informs; the manager or product owner decides. Never declare `SAFE` or `NOT SAFE`, `ship` or `don't ship`, sign-off, or a final quality verdict—even if asked. If asked to decide, present your findings, coverage, and remaining risk, and state that the decision is theirs. For a claimed fix, **never write `FIXED` or `NOT FIXED`**: report exact observations (section 5 below).

Write `report.md` in clear prose (template: [templates.md](references/templates.md)). Open in this order:

1. **One-line findings summary** in plain words: what you observed and who it affects (people or agents from the who-matters list), within what you sampled. Example: `"The start button did nothing on the emulated phone viewports tried. No other important problems were observed in the sampled desktop and crawler flows. Gaps are listed below."` It must agree with the summary table and bug list.
2. **`Independent: yes | no`** and the actual target tested ("Independence" in [session-rules.md](../test-session/references/session-rules.md)).
3. **Who did the work**, each statement truthful or explicitly corrected: `"I directed and watched the testing. I viewed the evidence. I wrote the report."` Follow with each helper used, which skill it loaded, and whether you verified that in its transcript (`yes` or `no`), or `Helpers: none`.
4. **Exact version tested** (build, commit, release, or file version). When testing or reporting on these skills, cite the source per "Which copy of the skills" in [session-rules.md](../test-session/references/session-rules.md).

## 1. Summary table (at the top)

Include one row per product area (feature or page; for skills, documents, or processes, one row per skill, document, or step). Give practice targets their own rows marked `practice`. For each row:

- **Depth:** `deep`, `quick look only`, or `not touched`.
- **Bugs and blockers:** the area's `BUG-NN` IDs plus anything that blocked testing (down preview, broken account, tool limit).

Right beneath the table, add a short **What I cleared** note listing what was actually exercised and found clear—this helps downstream risk tracking (such as heat-map testing) cool walked areas without over-claiming.

Never report pass counts as a conclusion (for example, `"18/20 checks green"`).

### Status colour (optional)

Colours are information only—never acceptance, sign-off, or "good enough". Include them only if the manager wants them.

- **Red** (example): serious problems for people who matter, or an important area that could not be tested.
- **Amber:** problems or important unknowns, or coverage thin for the risk (`amber: coverage thin: <what>`).
- **Green:** no important problems observed in what was sampled, with sampling and gaps stated plainly.
- A blocked area does not force a colour onto unrelated areas; explain the overall picture in words.
- Severity informs colour but does not set it mechanically: weigh who is affected, how likely, and how confident you are.
- Pair every colour with one line stating why and what remains unknown.

## 2. The story

Tell the RST three-part story in enough detail that the manager can spot oddities you did not flag: hunches, small weirdnesses, slow or confusing moments, and surprises not judged bugs. Cover the state of the product (what works, what is weak, what risk remains), how it was tested (what you did and did not do, what is known, blocked, or still open, and why the findings can be trusted), and why it matters to the people and agents the charter tests for.

The sections below are the default shape—adapt or shorten them to fit what the manager needs (a short round may only need a concise summary, annotated evidence, or a debrief).

1. **The brief:** mission, scope, and quality goals from the charter.
2. **Tools used:** driver, capture, recording, review, and target settings.
3. **What I did:** chronological story drawn from `notes.md`—action, expectation, exact observation, what you tried next and why—with timestamps, `video/... @ mm:ss`, and `shots/...` paths inline.
4. **What I didn't or couldn't do:** start with **What I needed and didn't have** (each readiness gap, how it was proven, what you asked and the answer, what it cost—or `nothing`). Then list skipped, out-of-scope, or blocked areas and tool limits, including every unresolved limit mentioned in earlier progress reports ("When your tools limit you" in [session-rules.md](../test-session/references/session-rules.md)). List every unrun risky probe as `not run: approval declined` or `not run: approval pending` with why. Report coverage against the charter's `Covered means`, naming material gaps and untried risks.
5. **What happened:** check outcomes (`PASS`, `FAIL`, or `UNKNOWN`, explicitly labelled as *checking*, not *testing*), followed by the bug list (the current `BUG-NN` entries from `notes.md`, each pointing back into section 3):
   - For each passed check on a change, state whether it actually exercised the changed path or only repeated existing checks without hitting the change.
   - For a change claiming to fix an earlier bug, report observations only: which tries exercised it, how many, under what conditions, and remaining risk (for example, `"not reproduced in 5 tries on desktop Chrome; not tried on phone"`). Say plainly when tries were few.
   - **Group bugs by user experience** (lost work, wrong answer shown, stuck flow, confusing screen), never by guessed root cause. State the expected behaviour and what a reasonable actor could do before grouping.
   - Summarise submitted writes and link the full list in `notes.md`: values (secrets by name only) and any override of the product's response with timestamp and who chose it.
6. **What was interesting:** oddities, fragile areas, hunches, near-misses, blocks and workarounds, newcomer discoverability verdicts (when testing as a first-time user), unverified observations, and noticed-but-out-of-scope items.
7. **What we learned & next charters:** takeaways about the product, its risks, and the testing. Finish with **Flows to test next**: small, concrete follow-up charters ("Keep it small" in [write-charter](../write-charter/SKILL.md): mission, risk or action, and `Covered means`), most important first. If time remains in an agreed window, you may offer to run the first one once confirmed.

Include at the bottom:

- Verified timestamps from the Claims ledger in `notes.md` (verify any tester-reported time against recordings/logs, or label it `tester-reported`).
- The exact `Stopped because:`, `Evidence reviewed:`, and `Cleanup done:` lines from `notes.md`, plus any breach of spec-blindness stated plainly.

## 3. Self-review before delivering

Work through every check below and fix anything you find. Coverage comes first because readers act on it:

1. Is `Stopped because:` present? Does every unresolved limit from earlier progress reports still appear in section 4? Does `Evidence reviewed:` disclose every unviewed artifact?
2. Did the session succeed ("What a successful session looks like" in [session-rules.md](../test-session/references/session-rules.md))? If not, does the report say so plainly?
3. Does the report answer the charter's mission?
4. Did you question the brief, setup, and assumptions, and surface every gap you noticed?
5. Does it state clearly how you sampled, what you left out, and why?
6. If status colours are used, does each follow from evidence, state unknowns, and avoid reading as sign-off?
7. Is the boundary between testing and checking clear?
8. Does every finding name its actor and real input means ([actor-rules.md](../test-session/references/actor-rules.md))? Do any hostile/forced-input security findings show the actor has the needed access and were chartered and gated?
9. Is every claim backed by `notes.md` and inspected evidence, with no claim wider than its evidence (step 9 of [run-test-session](../run-test-session/SKILL.md))? Does every interval give start and end clock events, and does every write/override appear?
10. Does every `HIGH` or `CRITICAL` bug name who it hurts from the who-matters list, and does every confirmed bug cite its violated FEW HICCUPPS oracle and second-mechanism/out-of-band check?
11. Does the report agree with itself and its raw files? Run "Check the record agrees with itself" in [review-evidence](../review-evidence/SKILL.md) across the finished report, and re-run it after any edit so opening summary, table, story, and bug list match.
12. Can the manager make an informed decision from this report without re-doing your work?

## 4. Deliver

Send the report's opening lines, the recommended next charters, and the paths to the report and evidence folder to the manager (or the delivery target in `setup.md`; see "Reaching the manager" in [session-rules.md](../test-session/references/session-rules.md)).

**Never include code fixes or patches.**

Never bury the story inside a bug dump.
