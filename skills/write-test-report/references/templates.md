# Report template

Used by [write-test-report](../SKILL.md). Adapted with credit from Dan Ashby (https://github.com/danashby/Exploratory-Testing-Skill); RIMGEA by Cem Kaner.

## report.md

Write in clear prose except the header block, summary table, and bug list. Drop or shorten sections the manager does not need.

```markdown
# QA report: <project>, <YYYY-MM-DD>
Findings summary: <one line, plain words: what was observed and who it affects, within what was sampled>
Evidence: <evidence folder>/<project>/<YYYY-MM-DD>-<your-name>/
Independent: <yes or no> · Target actually tested: <live, preview URL, or local with exact commit/version> (if unreachable: name the blocker and affected scope)
I directed and watched the testing. I viewed the evidence. I wrote the report. (correct any statement that is not true)
Helpers: <none, or each helper: its job, skill loaded, verified in transcript yes/no>
Evidence reviewed: <copied from notes.md; if incomplete or artifacts were unviewed, state what and which areas are affected>

## Summary

| Product area | Status colour (optional; info only, never acceptance) | Depth (`deep`, `quick look only`, `not touched`) | Bugs and blockers (incl. environment) |
|---|---|---|---|
| <feature, page, doc, or step> | <colour: one line why, for its users, and what is unknown> | <depth> | BUG-01, BUG-03; <blocker> |

**What I cleared:** <surfaces/flows exercised and found clear in what was sampled>

(Colour meanings: "Status colour" in write-test-report. Never report a pass rate as a conclusion.)

## 1. The brief
What the charter asked, what was in and out of scope, and the quality goals.

## 2. Tools used
Driver, capture, recording, review, and target settings.

## 3. What I did
Chronological story from notes.md: what I tried, expected, and saw (exact text, timings, errors), what I pivoted to next and why. Inline evidence paths (for example "At 09:06, shots/04-longname.png, video/rec-01.mp4 @ 04:20 ..."). Reference BUG-NN where each appears.

## 4. What I didn't or couldn't do
What I needed and didn't have: <each readiness gap, how proven, what I asked and the answer, what it cost; or "nothing">.
Skipped, out-of-scope, blocked areas, and tool limits (each with why and what it kept me from seeing).
Risky probes: "<probe>: not run: approval declined | pending".
Coverage against Covered means: what was covered and what was not.

## 5. What happened
Check outcomes (`PASS`, `FAIL`, or `UNKNOWN`, labelled as checking, not testing), followed by the bug list grouped by user experience:

BUG-NN entries in the write-bug-report format.

Submitted writes summary (link full list in notes.md; secrets by name only).
Recommendations for the owner to weigh, ordered by impact, with any causal hypothesis explicitly labelled as inference.

## 6. What was interesting
Oddities, fragile spots, hunches, near-misses, blocks and workarounds, newcomer discoverability verdicts (if applicable), unverified items, and noticed-but-out-of-scope items.

## 7. What we learned & flows to test next
Takeaways about the product, risks, and testing.
Recommended follow-up charters (small, concrete: mission, risk/action, Covered means), most important first.

Stopped because: <copied from notes.md; format in test-session/references/stopping-heuristics.md>
Cleanup: <the "Cleanup done:" line from notes.md>
```
