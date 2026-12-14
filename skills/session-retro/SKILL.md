---
name: session-retro
description: >-
  Run last, right after delivering a QA test report: write a short, honest
  retro.md covering shortfalls, readiness gaps, tool and skill friction, and
  next-charter carryovers, then send relevant feedback to the manager and skill
  maintainer.
---

# Session retro

Part of [test-session](../test-session/SKILL.md)—open that first if you came here directly. You own this phase. Rules for every phase: [session-rules.md](../test-session/references/session-rules.md).

You are here once the report has been delivered. **Always run the retro.** For a short round, a few concise lines are enough. Next: wait for the next request (a landed fix is a new request, starting at [write-charter](../write-charter/SKILL.md)).

Write `retro.md` in the session folder (or the agreed location). Keep it short, honest, and finished—a retro left half-written is not done. Include only the sections that have something real to say. Describe what happened and its concrete effect. **Never blame people.**

## Sections

1. **Where the session fell short of success** ("What a successful session looks like" in [session-rules.md](../test-session/references/session-rules.md)):
   - Which risks or user actions went unexplored?
   - If you stopped early, what stayed uncovered, what risk remains, and was that unmistakable in the report?
   - Which claims lacked evidence, could not be proven twice, or rested on late timestamps?
   - Where did the report disagree with itself?
   - What in the brief, skills, tools, or your own choices let that happen?
2. **Readiness** (step 8 of [write-charter](../write-charter/SKILL.md)): what did you need and not have? Did you ask? If not, why not?
3. **Friction and blockers:** what got in the way (environment, access, tools, time), and what did it cost?
4. **Feedback for the manager:** how clear were the brief and charter? Did decisions arrive in time? What would have helped?
5. **Feedback on tools:** what worked cleanly, and what was slow, flaky, or missing?
6. **Feedback on these skills:** what was unclear, missing, or misleading? Name the exact skill file.
7. **Next time:** one or two concrete lessons phrased as observations for future runs (for example, `"stopped before proving audio capture; prove the mission's core tool before charter confirmation"`), kept right here in `retro.md` (and in project notes if useful).
8. **Carry into the next charter:** open risks, untested areas, and unanswered questions to hand into the next session.

## Deliver feedback

Send the manager the shortfall, readiness, manager feedback, and skill feedback that apply, along with the path to `retro.md`, using the report's channel. If `setup.md` or house rules name a separate maintainer for skill feedback, send them the shortfall and skill feedback too.
