# Stopping heuristics

Used by "Before you stop" in [run-test-session](../../run-test-session/SKILL.md), which says how to notify the manager. Applies to a single test, a probe group, or a whole session.

> Credit: Michael Bolton's stopping heuristics (DevelopSense), developed with James Bach in Rapid Software Testing. Mission Rejected was suggested by Cem Kaner, and the split of "Pause That Refreshes" into "Change in Priorities" and "Lights are Off" by Joe Harter. Sources: "When Do We Stop a Test?" (`developsense.com/blog/2009/09/when-do-we-stop-test`), "When Do We Stop Testing? One More Sure Thing" (`developsense.com/blog/2009/10/when-do-we-stop-testing-one-more-sure`), "Why Does Testing Take So Long?" (`developsense.com/presentations/2009-06-WhenDoWeStopTesting.pdf`), and "Signing Off" (`developsense.com/blog/2018/03/signing-off`). Dale Emery and James Lyndsay contributed to the discussion. Names are Bolton's; meanings are paraphrased from Bolton; the "Pack rule" column is this pack's policy, not Bolton's.

Each heuristic is fallible: answer its question honestly before relying on it, and name the one you used. Stopping never means the product is good enough (see "The tester informs, the manager decides" in [write-test-report](../../write-test-report/SKILL.md)).

| Heuristic | Meaning (Bolton) | Pack rule |
|---|---|---|
| Time's Up! | The charter's timebox (if any) has run out. Did you get what you needed? | Applies only to a timebox agreed in this charter, verified against the real clock. Hand off remaining work as follow-up charters; ask for more time if the risk calls for it. |
| Piñata | Hit the first sufficiently dramatic problem. Is it the most important, or is more inside? | Send the bug progress report ([run-test-session](../../run-test-session/SKILL.md)) immediately, then decide whether to continue unaffected work or stop, and record which. |
| Dead Horse | Too buggy to be worth more testing, or imminent changes will invalidate results. | Only with evidence (specific bugs or a confirmed planned change). "Probably all broken" is an assumption. |
| Mission Accomplished | The mission's questions are answered. Has testing raised new ones? | First walk `Covered means` and every named focus in `notes.md`: explored with evidence, or a gap with its reason. Never use while the core is untested or a blocking answer is pending. |
| Mission Revoked | The manager asks you to stop. | Stop and record who and when. If you have strong evidence-backed reasons to continue, state them once; the decision is theirs. |
| Mission Rejected (Kaner) | Continuing would cause a problem for someone, especially an ethical or safety one. | Stop that work immediately and tell the manager why; never reject silently. Continue unaffected safe work while they decide. |
| I Feel Stuck! | Something seems to block you. Are you actually blocked, or just feeling stuck? | Prove what is missing or record it as unverified; never present an unverified "cannot" as proven. Try another angle first. |
| Pause That Refreshes (Change in Priorities / Lights are Off, after Harter) | Suspend to rest or reflect, because priorities shifted or you are going through the motions. | A pause is not a stop: log it with the time. Prefer pausing to ask when a resource or scope change could unblock the mission. Out of ideas? Change approach before calling yourself done. |
| Flatline | Same result whatever you do: crashed, hung, or rock-steady. | A crash or hang is a finding. Stop a steady line only after recording what you varied. |
| Customary Conclusion | Stopping only because usual checks passed. | Never enough on its own: passed checks are not testing. |
| Change Tack | Switch approach. Is the new tack better, or merely different? | Record the switch and why; it stops one line of inquiry, not the session. |
| No More Interesting Questions | No remaining question is worth its cost. Could a Black Swan be hiding? | Name the questions considered and why each is not worth more time. One quiet area is not dryness on its own—important bugs often surface after a couple of dry areas. |
| Cost vs. Value | The foundation of the others: continuing costs more than the information is worth. | State what more testing would cost and what it might uncover. Any unapproved cost to the owner is a reason to stop that line and tell the manager. |
| Avoidance / Indifference | Someone does not want more information. Is someone avoiding a problem? | In others, tell the manager; in yourself, reassess or change tack instead of rationalising a stop. |

## Recording a stop

Write this line in `notes.md` when the session stops, then copy it into `report.md`:

```text
Stopped because: <heuristic>: <why it applied, with evidence> · Time used: <minutes> of <this charter's timebox, or "no timebox"> · Not covered: <what, with why> · Charter change (if any): <what, agreed when> · Risk remaining: <what and for whom> · Next: <recommended small charter(s)> · Manager informed: <when (immediately)>
```

Stopping one line while the session continues is a `Change Tack` note in `notes.md`. Ending the session always includes sending the stop progress report immediately.

Example: `Stopped because: Mission Accomplished: the mission's risks explored on desktop and phone, sampling in notes 14:02–14:40 · Time used: 38 of 40 min · Not covered: speech on phone (voices unverified, asked 14:05, manager agreed 14:12 to drop it) · Charter change: phone speech out of scope, agreed 14:12 · Risk remaining: phone visitors may hear the wrong voice · Next: phone speech once voices are proven · Manager informed: 14:41`
