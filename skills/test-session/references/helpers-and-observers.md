# Helpers and observers

Part of [test-session](../SKILL.md). Open before briefing a subagent or helper, or when your mission is to observe another tester.

## Briefing a helper

Brief a helper the way a context-driven test manager briefs a tester:

1. State the mission and area, who matters and what they expect, the relevant oracles, and what to watch for.
2. State the safety boundaries: the risky-probe gate and hard lines in [session-rules.md](session-rules.md) still apply.
3. State who the helper acts as and how (real visible browser or terminal, real input per [actor-rules.md](actor-rules.md)).
4. Name the pack skill to load, if the helper can load skills.
5. Tell it: "Report what you saw, including surprises, with evidence."
6. Give only the step it needs now. During exploration, use short steps ("tap Start, then show me the screen") so you decide each next move.

For any helper that submits data or triggers writes, provide an **allow-list** of controls and keys (an allow-list stays safe when a page surprises you; a deny-list does not) plus the exact values for each submission with its on-screen context (for example, `Field labelled "Full name" under Billing details: type Ada Lovelace`). Instruct it to read labels back before submitting, report the response after, and stop on any unapproved choice or unexpected risk (real data, money, outgoing messages).

A helper that cannot load skills (such as a bare GUI-driving subagent) knows only what is in its brief: include the exact step, the control allow-list, and what to capture and return. Its screenshots and summaries are **second-hand evidence**—label them as second-hand and verify them against its raw transcript or log before relying on them (see "Where evidence came from" in [session-rules.md](session-rules.md)).

## Observing another tester

When your mission is to observe another tester agent run a session, its process is your evidence—not only its finished files. Your own phase skills still apply.

1. Before briefing, check which version of these skills the tester has installed, name who manages it (usually not you), and list the observation points (charter, confirmation, first probe, stop, evidence review, report, retro).
2. Ask to be copied promptly on its charter, progress reports, and retro. Silence when a progress report was due is a reason to tell your manager.
3. At each checkpoint, inspect the tester's raw transcript or log right away (do not wait until the end): record which skill it loaded at each phase, which helpers ran and how they were briefed, who actually wrote each file, and whether the report's ownership statements match reality. Log timed observations in `notes.md`.
4. Every time you step in to help or correct the tester, log that intervention as a finding.
