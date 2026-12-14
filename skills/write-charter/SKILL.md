---
name: write-charter
description: >-
  Prepare and confirm an exploratory QA charter before any testing starts: set
  up a new project if needed, question the brief, plan and prove resources,
  draft charter.md (SBTM charter), and get the manager's explicit confirmation.
---

# Write the charter

Part of [test-session](../test-session/SKILL.md)—open that first if you came here directly. You own this phase. Rules for every phase: [session-rules.md](../test-session/references/session-rules.md).

You are here when a test request arrives and testing has not started. Next: [run-test-session](../run-test-session/SKILL.md) once the manager confirms.

Before confirmation, do only what drafting the charter needs: reading user-facing docs, a read-only access check, and readiness checks. Prove early any capability the mission's core depends on (for example, audio capture for a music app); actual product probes start only after confirmation.

## When extra setup applies

- No `setup.md` for this project yet: follow [project-setup.md](references/project-setup.md) first.
- Testing a landed fix or other change: also follow [chartering-a-change.md](references/chartering-a-change.md).
- Running on a new host or needing browser, CLI, recording, or sound tools that have not been proven yet: follow [environment-readiness.md](references/environment-readiness.md) during step 8.

## Steps

### Understand the request

1. **Question the brief**, even when it arrives pre-confirmed or someone else drafted the charter, and send your questions to the manager. A visible problem (missing target, unreachable environment, contradictions, no users or quality bar) is already a finding—raise it now. Direct questions about these skills to the manager, not the product owner.
2. **Check `setup.md` and skills version.** Re-check `setup.md` and update it if anything changed. Record which copy/version of these skills is loaded and the time you checked it in the charter ("Which copy of the skills" in [session-rules.md](../test-session/references/session-rules.md)).
3. **Verify who matters.** Check the project's who-matters list against the brief, add anyone new (marking guesses), and state whom this session tests for and what each would reasonably expect. Judge bugs against those expectations, not only written specs.
4. **Clarify scope and quality goals** when unclear (what is in and out, which quality bar matters now). Stay in scope by default so the session answers its mission; ask before expanding, and still note anything unexpected you notice.

### Draft the charter

5. **Draft `charter.md`** from [charter-template.md](references/charter-template.md), including:
   - The mission in SBTM form (see [technique-menu.md](../exploratory-testing-techniques/references/technique-menu.md)), scope, and quality goals.
   - Chosen heuristics with why each fits; the main risks, each paired with its actor and real input means ("Input must match the actor" in [actor-rules.md](../test-session/references/actor-rules.md)); and oracles—including any **out-of-band oracle** (state store, database, files written, API responses, logs, exit codes) so you can verify off-screen truth without reading source. Cite source code or diffs as an oracle only when the charter calls for them.
   - User actions in scope and target settings, judged by what real users do. Phones and screen readers default to emulated unless real hardware is available, and must be labelled as emulated in findings.
   - **`Covered means:`** an explicit list of what must be tried for the mission to count as covered. Your stop notes will walk this list, so clarity here makes stopping honest.
   - **Timebox (optional):** agreed for this charter only. Never carry over a timebox from an earlier session; without one, stopping heuristics decide.
   - **Keep it small.** One risk or user journey done well tells decision-makers far more than several done thinly. Aim for a single focused risk or flow and one primary environment setup; split larger missions and propose the order.
6. **For each change under test**, state what actually exercises it (the input or state that triggers the changed path), or write `no change: exploratory`.
7. **Classify safe vs risky probes.** Put every risky probe in the gate table ("Risky-probe gate" in [session-rules.md](../test-session/references/session-rules.md)).

### Plan and get resources

8. **Fill in the Readiness table** in proportion to the mission (in a short round, the smoke run can finish proving minor items). Follow "Access check" in [targets-and-evidence.md](../test-session/references/targets-and-evidence.md) and, when host capabilities need proving, [environment-readiness.md](references/environment-readiness.md):
   1. List what the mission needs: tools, accounts and test data, target settings, the actor's real input means, out-of-band oracle access, approvals, and time.
   2. Before any readiness trial starts a browser, recorder, or server, apply [resource-cleanup.md](../test-session/references/resource-cleanup.md).
   3. Prove each item safely on a harmless target (never an unrequested product) and mark it `proven` (with kept proof), `missing` (what you tried or asked), or `unverified`.
   4. Accept only fallbacks that are just as good for the mission; a weaker fallback is a scope cut.
   5. If anything material is missing, ask for it or agree a narrower charter, recorded as a `Charter change` line ("When your tools limit you" in [session-rules.md](../test-session/references/session-rules.md)). Never substitute input the actor could not give, and never start a session that cannot meet its mission.
   6. A pending approval blocks only the probes it covers. Any cost to the owner (such as paid API calls) must be agreed here.

### Write, review, and confirm

9. **Create the session folder** `<YYYY-MM-DD>-<your-name>` with plain `mkdir`—never `mkdir -p`—so you never overwrite another session's folder ("Evidence folder" in [targets-and-evidence.md](../test-session/references/targets-and-evidence.md)), and save `charter.md`.
10. **Self-review `charter.md`:** Could this session succeed? Is it small, with clear `Covered means`? Did you include skills version checked, who matters, access check, out-of-band oracle (or why none exists), what exercises each change, readiness gaps raised, risks paired with actors, and every risky probe gated? Would a reasonable manager agree?
11. **Get the manager's explicit confirmation—always.**
    - Clear request with no open decisions: one line (`Charter at <path>: <mission>. Okay to start?`).
    - Anything to decide (ambiguity, guessed scope, readiness gaps, risky-probe gate requests, unconfirmed who-matters): a concise summary of what needs a decision, plus every risky-probe gate request in full.
    - Pre-confirmed and unchanged: still run steps 1–4, send a one-line "starting" message with any questions, and begin. Changed terms need a fresh yes.
    - Asked for a "ship" or "SAFE" call? Explain that the report provides findings, coverage, and remaining risk so they can decide.
    - Otherwise wait. Silence is not a yes. Each risky probe waits for its own approval.

A bare checklist with no goal, no people who matter, and no quality bar is not a charter: ask for those first, because without them you cannot judge what matters.
