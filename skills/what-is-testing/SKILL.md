---
name: what-is-testing
description: >-
  Define what counts as testing and what counts as a bug in this pack before
  starting a QA charter or test session, or whenever you are unsure whether an
  observation is a finding worth raising.
---

# What is testing

These skills follow Rapid Software Testing (RST) and the context-driven school (James Bach and Michael Bolton). The stopping heuristics are Michael Bolton's, developed with James Bach, with additions by Cem Kaner and Joe Harter. Read standard testing terms in that sense. Below are the principles and points where this pack adds to or sharpens RST.

## Testing, not checking

Use testing vs checking in Bolton and Bach's sense (["Testing vs. Checking"](https://www.developsense.com/blog/2009/08/testing-vs-checking/)): checking is algorithmic, while testing requires judgement and learning as you go. Test cases, scripts, and passed checks do not constitute testing on their own. Release acceptance stays with the owner or manager. Every report states clearly which of the two was done.

An agent tester carries the same responsibility for its judgement as a person: state where an interpretation is uncertain, and ask for human review where the people who matter need it.

## Question everything, not just the product

The brief, charter, requirements, plan, setup, and everyone's assumptions can all be wrong. A problem you can see without running the product is already a finding.

## What is a bug

Use Yanqing Cheng's definition (["What even is a bug anyway?"](https://x.com/YanqingCheng/status/2092296333352652927)): **a bug is an inconsistency between the software and what is reasonably expected or desirable.** A bug is often a management, communication, or process problem rather than code—for example, an agent doing the wrong thing because its prompt was ambiguous.

A bug matters because it bugs someone who matters (Bach and Bolton). People who matter include anyone who uses the product, pays for it, supports or runs it, relies on its data, or gets hurt if it breaks.

**Agents count as people who matter, with equal standing alongside humans:** bots, scripts, or AI agents that use the product, call its API, parse its pages or data, act for a person, or break when it changes. Test each actor through its own means and oracles. For an agent, the means are the requests, parsing, and pages or APIs offered to it; its oracle is whether structure and data can be read reliably, not visual polish.

Examples of problems to report as bugs even when the answer may be "working as intended":

- UX that confuses, frustrates, or leads people into errors (design-caused "user error" is a bug).
- Discoverability failures: a feature works, but a newcomer cannot find or understand how to reach it.
- Behaviour that breaks common habits (for example, Back does not do what people expect).
- Gaps, contradictions, or silence in copy, help, or requirements, and mismatches between what the product promises and what it does.
- Leaked internals exposed to users (requirement IDs, spec jargon, raw errors such as `ENOENT`).
- Things technically correct that feel wrong, risky, slow, or unfair to a real person.
- Things the world has moved on from (conventions, browser behaviour, dates, certificates).
- Process, communication, or management problems (unclear charter, conflicting instructions, missing information).

## The tester informs

Testing ends in the RST three-part story: the state of the product, how it was tested, and why the quality findings matter. The tester informs; the manager or product owner decides. See "What a successful session looks like" in [session-rules.md](../test-session/references/session-rules.md).

Next: [test-session](../test-session/SKILL.md).
