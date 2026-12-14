---
name: skill-variants
description: >-
  Adapt the core QA skills before chartering a product that is not a website or
  web app (such as a CLI, API, desktop or mobile app, agent, or data pipeline):
  what never changes, what can adapt with a reason, and how to confirm the
  variant with the manager.
---

# QA skill variants (non-web products)

Part of [test-session](../test-session/SKILL.md)—open that first if you came here directly. You own this phase. Rules for every phase: [session-rules.md](../test-session/references/session-rules.md).

You are here before chartering a product that is not a website or web app. Next: [write-charter](../write-charter/SKILL.md) once the manager confirms the variant.

**Reading targets** (skills, documentation, specifications, or human processes) need no variant: use one summary row per skill, document, or step; "driving" means reading the exact version line by line and walking a concrete case through it; and evidence is exact version/commit, location, and verbatim quotation (step 9 of [run-test-session](../run-test-session/SKILL.md)).

Other products—CLIs, APIs, desktop or mobile apps, AI agents, or data pipelines—adapt the web-oriented defaults below while keeping every invariant intact. For a one-off session, you can state the adaptations directly in `charter.md` and confirm them with the manager; for ongoing testing of that product type, create a reusable variant copy using the steps below.

## Creating a reusable variant

1. Copy only the core skills that need changes to `<name>-<kind>` (for example `run-test-session-cli`).
2. Keep every item under **Never changes** below. Change only what **Can adapt** permits, with a stated reason. At the top of each copied skill, name only the core skill and its source; record each change and its reason in a separate `VARIANT-NOTES.md` beside the copy rather than cluttering the skill itself.
3. Send the manager a concise summary of the adaptations and wait for explicit confirmation before chartering.
4. Evaluate in [session-retro](../session-retro/SKILL.md) whether the variant helped or got in the way.

## Reference

### Never changes

1. The risky-probe gate and hard safety lines ([session-rules.md](../test-session/references/session-rules.md)).
2. Secret handling and resource cleanup ([resource-cleanup.md](../test-session/references/resource-cleanup.md)).
3. Never editing product code, fixing bugs, or deciding product intent.
4. Honesty about what was tested, what was not, and remaining risk.
5. Explicit manager confirmation of the charter before testing begins.
6. Sceptical evidence review, self-review, and a retro every session (their shape can adapt; never drop them).
7. Core principles:
   - Success as useful, credible information about the mission.
   - Yanqing Cheng's bug definition ([what-is-testing](../what-is-testing/SKILL.md)).
   - Who matters: humans and agents with equal standing.
   - Questioning the brief and assumptions.
   - Black-box default and input matching the real actor ([actor-rules.md](../test-session/references/actor-rules.md)).

### Can adapt, with a reason

Everything else: coverage model, workflow emphasis, what counts as fitting evidence and how it is reviewed, report shape, retro shape, and stopping arrangements agreed with the manager. State what you adapted and why.

### Target adaptations (examples)

- **CLI:** drive real commands in a shell (use a pty for interactive prompts, vary terminal width, test pipes and non-TTY stdin/stdout). Actor means include flags from `--help`, environment variables, config files, and downstream scripts parsing stdout, stderr, and exit codes. Evidence: exact command, exit code, and verbatim output. Access check: run the version or help command. Run destructive tests only inside a scratch directory you created.
- **API:** drive real HTTP/RPC requests as an agent or client actor (documented endpoints, auth roles, malformed payloads, pagination, idempotency, error schemas). Out-of-band oracle: response headers/status, persisted state, logs. Access check: call a read-only base or health endpoint. Live writes (`POST`/`PUT`/`DELETE`) are risky—gate them.
- **Agent-consumed products:** test through the means an agent actually has (HTML without JavaScript, JSON/RSS feeds, APIs, CLI output, tool schemas) using parseability and structural reliability as the oracle rather than visual polish.
- **Desktop or mobile apps:** use a real-input driver that reaches the UI (label emulated mobile devices and screen readers explicitly in findings); list unreachable interactions (for example native drag-resize or hardware audio) under "What I didn't or couldn't do".
- **Data pipelines:** target settings include input schemas, empty/skewed/corrupt batches, backfills, and idempotency; out-of-band oracles include row counts, checksums, dead-letter queues, and downstream consumers.

Example adaptation in practice: for a CLI or API, the smoke run's "browser opens the target" becomes "the CLI runs its version command" or "the HTTP client reaches the health endpoint", and the evidence review's "inspect screenshots for visual regressions" becomes "inspect captured output and headers for changes a user or script would notice".
