---
name: run-test-session
description: >-
  Run an exploratory QA session once the manager has confirmed the charter:
  live timestamped notes, realistic probing, trustworthy evidence capture,
  double-checking failures, reasoned stopping, and wind-down.
---

# Run the test session

Part of [test-session](../test-session/SKILL.md)—open that first if you came here directly. You own this phase. Rules for every phase: [session-rules.md](../test-session/references/session-rules.md).

You are here once the charter is confirmed (run risky probes only once each is explicitly approved). Next: at the first bug, open [write-bug-report](../write-bug-report/SKILL.md); when you are ready to stop, complete "Before you stop" below, then open [review-evidence](../review-evidence/SKILL.md). Less-used detail (timing windows, automated checks, claims ledger, video review): [evidence-detail.md](references/evidence-detail.md).

## Progress reports

**Send the manager a brief progress report (`did`, `saw`, `next`) at each recognisable checkpoint: after the smoke run, when you find a bug, when the plan or scope changes or you are blocked, and at the stop.** Copy any observer the charter names. Keep any unresolved tool or access limit in every later progress report until resolved. Carry on with safe work unless told otherwise.

## Start

1. **Send a one-line start notice** to the manager with the charter path.
2. **Keep live timestamped notes in `notes.md`** (template: [notes-template.md](references/notes-template.md)). Write each line *after* the event happens, never ahead of time, stamped from a real clock call (for example `date +%T`). Log every action, expectation, observation, and hunch unfiltered. Never reconstruct a missed timestamp: give a missed line the time you actually write it, marked `(late entry)`.
3. **Capture with a clock you can trust** where the target and host support it (for a web or desktop UI, screenshots plus screen recordings with a burned-in clock or logged start time in `notes.md`; for a CLI, exact commands, timestamps, exit codes, and verbatim stdout/stderr). Prefer several short clips over one giant file. Read reported times off that clock. If capture fails, pause work that depends on it and tell the manager; switch only to a fallback agreed at readiness.
4. **Smoke run:** inside any required host lock ([resource-cleanup.md](../test-session/references/resource-cleanup.md)), run one short pass proving your driver reaches the exact target version and your capture plays back cleanly with its clock (for video, check duration with `ffprobe` and inspect one frame yourself). Note anything still unchecked, then send your first progress report.

## Explore

Explore realistically ("You own the testing" in [test-session](../test-session/SKILL.md)).

5. **Choose where to start and note why.** An open look over the affected surfaces often reveals surprises early.
6. **Check actor fidelity before each probe** ("Input must match the actor" in [actor-rules.md](../test-session/references/actor-rules.md)):
   - Maintain the coverage list of user actions in `notes.md`, including what users can reasonably believe they can do—something that looks clickable and does nothing is a finding.
   - Where a journey matters, take it all the way to its end as that user would. Using a direct URL or shortcut is fine to reach a surface, but does not test navigating there—do not claim you tested the path.
   - **Newcomer discoverability:** when exploring as a first-time user, judge each step as `works-and-discoverable`, `works-but-not-discoverable` (a failure), `broken`, or `missing`.
7. **Drive with narrow probes**, one focused question each (for example, "type a 10,000-character name in signup with real keystrokes, submit, and record the exact UI response, console errors, and out-of-band state").
   - Never claim a test you did not actually drive (or, for a reading target, read).
   - Never force a failed action: record it and investigate "Tool or product?" in [actor-rules.md](../test-session/references/actor-rules.md).
   - **Be determined:** when blocked early, try reasonable workarounds (paste instead of typing, another route, defaults, reload or relaunch) so you uncover bugs beyond the first blocker, logging every block and workaround. Remember: a workaround never clears the original failure.
   - Briefing a helper or driver: [helpers-and-observers.md](../test-session/references/helpers-and-observers.md).
8. **Work the charter's heuristics by risk and follow hunches ("bugs cluster").** Move deliberately between breadth and depth (repeat anything flaky, reload or hit Back mid-action, test boundaries, relaunch persistence, compare UI against the out-of-band oracle), logging each pivot and why. Push as hard as the risks warrant on safe targets. Stuck? Open [exploratory-testing-techniques](../exploratory-testing-techniques/SKILL.md).

## Evidence

9. Maintain evidence discipline as you go:
   - **Match evidence to the claim and target, with a timestamp.** Interactive UI: screenshots, console/network logs, or clips (a screenshot alone cannot prove timing or cause). CLI/API: exact command or request, status/exit code, verbatim output. Reading target: exact version, location, exact quotation, and when read.
   - **Prove it twice before confirming a bug:** confirm a failure through a second independent mechanism—and the out-of-band oracle where one exists—before marking it `reproduced`, because gated controls and missed clicks mimic bugs. Record anything you cannot prove twice as `unverified` (or `seen once, no evidence`); never drop it.
   - Save screenshots as `shots/NN-<slug>.png`, log every path, and check each image matches its label before citing it.
   - Mark each finding `observed`, `reproduced` (with conditions), `inferred`, or `unverified`, and state what evidence is missing.
   - Define every time interval by its start and end events as clock times, never a bare duration.
   - Know what your tools can actually observe (a timing window, a blocked request), and note which attempts could have exposed the issue. A result your tool could not obtain is `unknown`, not `fail`.
   - Log every write action (save, submit, override): time, value (secrets by name only—see [session-rules.md](../test-session/references/session-rules.md)), the product's response, and who chose it.
   - Label second-hand evidence (a helper's shot or summary) as second-hand ("Where evidence came from" in [session-rules.md](../test-session/references/session-rules.md)).

## Before you stop

Stopping early is fine, and leaving areas unfinished is fine. What matters is that decision-makers can see clearly what was covered, what was not, and what risk remains; never make coverage look bigger than it was. Complete these in `notes.md` before opening [review-evidence](../review-evidence/SKILL.md):

10. Write the stop notes:
    1. **Walk the charter.** For every risk and every `Covered means` item (or every in-scope user action if none was listed), write one line: `covered` (with evidence path), or `not covered` and why. For any tool limit, state what it kept you from seeing.
    2. **Open [stopping-heuristics.md](../test-session/references/stopping-heuristics.md) every time**, record it in the skill log, choose the heuristic that honestly fits, and answer its question in one line.
    3. **Write the `Stopped because:` line** in the exact format in [stopping-heuristics.md](../test-session/references/stopping-heuristics.md).
    4. **Send the stop progress report** quoting that line, with the small follow-up charter(s) you recommend next.
    5. If time remains after delivering the report, you may propose a next small charter and wait for confirmation before starting it.

## Wind down

11. Stop each recording cleanly by its own PID (`kill -INT` so the file finalizes), wait for exit, and verify it decodes. Stop helpers you no longer need; you may keep processes that evidence review needs until final cleanup runs at the end of [review-evidence](../review-evidence/SKILL.md). Open [review-evidence](../review-evidence/SKILL.md).
