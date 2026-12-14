# Actually Good QA Skills

A standalone, runtime-agnostic pack of exploratory QA tester skills for AI agents—in the Rapid Software Testing (James Bach and Michael Bolton) and context-driven tradition.

Point your agent at a web app, CLI, API, desktop or mobile app, or a reading target (skills, docs, or a process). It questions the brief, agrees a small charter with you, proves its tools and access, explores realistically like the real human or agent actors who matter, reviews its own evidence sceptically, reports findings and remaining risk in plain prose, and runs a short honest retro. It finds and reports problems; it never fixes code or signs off on a release.

> **Status: early standalone release — not yet fully tested.** This edition was freshly rewritten to be standalone and portable across agent runtimes (Claude Code, Codex, Cursor, and other `SKILL.md`-compatible agents). It has **not yet been thoroughly tested** across different runtimes, models, or diverse product types. Expect rough edges, read [Status and known limits](#status-and-known-limits) below, and tell us where it misfires.

## What makes this pack different

- **It tests, not just checks.** Before touching the product, the tester questions the brief: who matters here, what would they reasonably expect, and what could go wrong? Risk steers where it goes broad and where it goes deep. Every session runs under a charter you confirm, even if only with a one-line reply.
- **Agents count alongside humans.** Bots, scripts, and AI agents that call APIs, parse pages, or read CLI output have equal standing as people who matter—tested through their own means and oracles (parseability and structural reliability, not visual polish).
- **It stays black-box and matches real actor input.** By default, the tester reads only what a real user has (README, `--help`, user docs, known bugs) so discoverability stays testable. Every finding names its actor and counts only if that actor could genuinely produce that input (real keystrokes, visible controls, interactive pty, documented API calls)—never forced clicks or DOM edits, unless a chartered, gated security session tests a hostile actor.
- **It proves its tools and asks for what it needs.** Between drafting the charter and probing, a readiness step proves access, drivers, capture, and out-of-band oracles on harmless targets, surfacing gaps or negotiating a narrower scope instead of silently ploughing on.
- **It reviews its own evidence sceptically.** Failures are confirmed through a second independent mechanism (or an out-of-band oracle) before being called reproduced, every cited screenshot or recording frame is opened and inspected, helper transcripts are audited, and anything unviewed is disclosed plainly.
- **It knows when to stop, and never signs off.** There is no mandatory timebox. The tester chooses honestly from Bolton and Bach's stopping heuristics and writes a `Stopped because:` line with what was missed and what risk remains. Testers inform; owners decide—never `SAFE`, `ship`, `FIXED`, or `NOT FIXED`.
- **It stays safe.** Risky probes (live writes, destructive actions, outgoing messages, payments, load hammering, security probing) require explicit approval first. Hard lines hold even with approval: never use real personal credentials or payment methods, and never message real people outside the test.

## How a session flows

1. **Charter ([`write-charter`](skills/write-charter/SKILL.md)):** a request arrives (including a landed fix or change); the tester sets up `setup.md` if new, questions the brief, drafts a small SBTM charter, and gates risky probes.
2. **Readiness ([`environment-readiness.md`](skills/write-charter/references/environment-readiness.md)):** prove access, drivers, capture, and out-of-band oracles; raise gaps; get explicit manager confirmation.
3. **Session ([`run-test-session`](skills/run-test-session/SKILL.md)):** explore realistically with live timestamped `notes.md`, trustworthy captures, progress checkpoints, and bug entries written immediately via [`write-bug-report`](skills/write-bug-report/SKILL.md).
4. **Evidence review ([`review-evidence`](skills/review-evidence/SKILL.md)):** stop for a named heuristic, sceptically inspect every artifact behind every claim, audit helper transcripts and logs, check self-consistency, and clean up.
5. **Report ([`write-test-report`](skills/write-test-report/SKILL.md)):** deliver a story-first `report.md` with area coverage (never pass counts), what was cleared, bugs grouped by user experience, remaining risk, and recommended next charters.
6. **Retro ([`session-retro`](skills/session-retro/SKILL.md)):** write a short, blameless `retro.md` on what got in the way and carry open risks into the next charter.

## Install

### Claude Code (plugin)

```text
/plugin marketplace add tollens-ai/actually-good-qa-skills
/plugin install actually-good-qa@tollens-actually-good-qa
```

Start a session with `/actually-good-qa:test-session` (or `/test-session` if no other plugin claims the bare name), and tell the agent what target and risks you want explored.

### Codex CLI or IDE extension

Ask the built-in skill installer to install all ten skill directories from `skills/`:

```text
$skill-installer Install all skills under skills/ from the GitHub repository tollens-ai/actually-good-qa-skills.
```

Then invoke `$test-session` with your test request. Restart Codex if newly installed skills do not appear immediately.

### Cursor and other `SKILL.md` agents

1. Clone or download this repository.
2. Copy **every** folder inside `skills/` into your agent's skills directory, keeping each folder's exact name and `references/` subdirectory.
3. Point your agent at [`skills/test-session/SKILL.md`](skills/test-session/SKILL.md) with your test request.

Copy the whole `skills/` directory rather than a subset: the skills cross-reference each other with relative Markdown links that resolve when the folders sit side by side.

## Skills, in the order a tester uses them

| Skill | When to open it |
|---|---|
| [`what-is-testing`](skills/what-is-testing/SKILL.md) | Read first: Rapid Software Testing principles, Yanqing Cheng's bug definition, and equal standing for human and agent actors. |
| [`test-session`](skills/test-session/SKILL.md) | **Start here.** Session index: ownership of testing, always-on rules, and which phase skill to open at each trigger. |
| [`write-charter`](skills/write-charter/SKILL.md) | When a test request or landed change arrives: project setup, questioning the brief, readiness proving, drafting `charter.md`, and confirmation. |
| [`run-test-session`](skills/run-test-session/SKILL.md) | Once the charter is confirmed: live notes, trustworthy capture, realistic probing, prove-it-twice, stopping heuristics, and wind-down. |
| [`write-bug-report`](skills/write-bug-report/SKILL.md) | The moment a bug is found: one full `BUG-NN` entry, violated FEW HICCUPPS oracle, actor and real means, harm-based severity, and RIMGEA advocacy. |
| [`review-evidence`](skills/review-evidence/SKILL.md) | After stopping and before any status or report: sceptical inspection of artifacts, before/after comparison, transcript audit, self-consistency check, and cleanup. |
| [`write-test-report`](skills/write-test-report/SKILL.md) | After evidence review: opening summary, area table and "What I cleared", RST three-part story, user-grouped bugs, self-review, and delivery. |
| [`session-retro`](skills/session-retro/SKILL.md) | Last, right after delivery: short, honest `retro.md` and feedback to the manager and skill maintainer. |
| [`skill-variants`](skills/skill-variants/SKILL.md) | Before chartering a non-web product (CLI, API, desktop/mobile app, AI agent, data pipeline): what never changes and how to adapt. |
| [`exploratory-testing-techniques`](skills/exploratory-testing-techniques/SKILL.md) | Toolbox used throughout: FEW HICCUPPS oracles, SFDIPOT, FCC CUTS VIDS tours, Kaner attacks, data heuristics, FAILURE, and Dan Ashby's reference library. |

Key references: [session rules](skills/test-session/references/session-rules.md), [actor rules](skills/test-session/references/actor-rules.md), [stopping heuristics](skills/test-session/references/stopping-heuristics.md), [environment readiness](skills/write-charter/references/environment-readiness.md), and [heuristics](skills/exploratory-testing-techniques/references/heuristics.md).

## Optional house rules

You can add your own project- or team-specific house-rules skill for local conventions (shared-machine leases, where test accounts and secret names live, reporting channels, or custom severity scales). These skills never depend on one, and none ships here; house rules add to this pack and never replace it.

## Status and known limits

We are publishing this standalone edition early so Tollens's open skill-pack portfolio is clear and usable right away—not because every corner is battle-tested:

- **Not yet fully tested across runtimes or products.** This standalone rewrite removes earlier single-runtime scaffolding and folds in safeguards from our single-skill exploratory QA work, but it has **not yet been systematically run end to end** across Claude Code, Codex, Cursor, or diverse product types (web apps, CLIs, APIs, mobile apps, agent-consumed surfaces, and data pipelines).
- **Light empirical evidence on session depth.** Earlier sessions that shaped these rules ran mostly on a single product; how deeply different models explore before stopping—and where multi-skill routing adds friction vs value—still needs broader real-world runs.
- **Host capture and audio remain environment-dependent.** Screen recording with burned-in clocks, attributed browser audio, and desktop drag/gesture testing depend on whatever drivers and OS tools exist on your host; headless harnesses cannot observe everything a visible display can.
- **No house-rules skill ships here.** Shared-machine lock commands, secret store names, and team notification channels are intentionally left to your environment.

## Part of the Tollens skill-pack portfolio

This repository is one of four standalone open-source skill packs from **Tollens**:

- **[`tollens-ai/quality-strategy-skills`](https://github.com/tollens-ai/quality-strategy-skills)** — interview-driven quality, test, evaluation, process, and tooling strategy skills.
- **[`tollens-ai/heat-map-qa-skills`](https://github.com/tollens-ai/heat-map-qa-skills)** — heat-map-driven system testing that tracks product risk across sessions and chooses what to charter next.
- **[`tollens-ai/actually-good-qa-skills`](https://github.com/tollens-ai/actually-good-qa-skills)** *(this repo)* — hands-on exploratory QA tester skills for running individual sessions with real actor fidelity and sceptical evidence review.
- **[`tollens-ai/effective-comms-skills`](https://github.com/tollens-ai/effective-comms-skills)** — audience-fit preparation and review skills so agent-written reports and docs land cleanly with their reader.

## Feedback

Concrete misfires are the most valuable feedback:

- **Open a [GitHub issue](https://github.com/tollens-ai/actually-good-qa-skills/issues)** describing which runtime and model you used, what target you tested, where a skill helped or got in the way, and what happened instead.
- **Share privately:** [join the Tollens mailing list](https://tollens.ai/) and reply through the contact details you receive there.

Please omit private project data, credentials, and customer data from public issues.

## Credits

- **James Bach and Michael Bolton:** Rapid Software Testing, the context-driven school, FEW HICCUPPS, and the [stopping heuristics](skills/test-session/references/stopping-heuristics.md) (Bolton's names, developed with Bach, with **Cem Kaner**'s Mission Rejected and **Joe Harter**'s split of Pause That Refreshes).
- **Dan Ashby:** techniques adapted from his [Exploratory Testing Skill](https://github.com/danashby/Exploratory-Testing-Skill), keeping every author credit he gives (including **Cem Kaner**'s attacks and RIMGEA, **Michael D. Kelly**'s tours and MCOASTER, **Elisabeth Hendrickson**, **James Lyndsay**, **Dale Emery**, **Ben Simo**, and others). [`heuristics.md`](skills/exploratory-testing-techniques/references/heuristics.md) reproduces his text unchanged apart from labelled pack notes, under the MIT License. See [NOTICE.md](NOTICE.md).
- **Yanqing Cheng:** the definition of a bug, ["What even is a bug anyway?"](https://x.com/YanqingCheng/status/2092296333352652927), and the original design of this skill pack.

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Yanqing Cheng. Third-party notices are in [NOTICE.md](NOTICE.md).
