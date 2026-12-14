# Evidence detail

Part of [run-test-session](../SKILL.md). Open when the charter involves timing-dependent behaviour, automated sweeps, a video-review helper, or findings whose exact timestamps will be reported.

- **Timing-dependent behaviour:** measure what your tools actually do (the real gap between actions), and log each attempt as inside or outside the timing window. Keep every attempt and revise your timing model when results contradict it. If your tools cannot reliably hit the window, follow "When your tools limit you" in [session-rules.md](../../test-session/references/session-rules.md).
- **Accidents count:** a mis-click or setup slip that still produces the state under test is a real attempt—timestamp it and report it honestly.
- **Automated sweeps** (for example, checking links across a site): record each result as `pass`, `fail`, or `unknown`. Mark `fail` only when evidence confirms the problem; mark anything your tool could not obtain as `unknown` with why. Report counts separately, verify an important `unknown` by hand, and never hammer past a rate limit or block.
- **Claims ledger** (in `notes.md`): tag each time or fact a finding rests on as `video-verified`, `server-verified`, `out-of-band-verified`, or `tester-reported`.
- **Headless recording:** when recording a headless browser, burn a real clock into the capture (or record a clear start timestamp) and log each scripted event's wall-clock time alongside it so frames map cleanly back to `notes.md`.
- **Video-review helper (optional):** if you delegate clip inspection to a multimodal/video-review helper to spot flicker, layout jumps, slow loads, or fleeting error toasts, label its findings as second-hand (`from video review`) and verify key moments yourself before relying on them.
