# Session rules (every phase)

Part of [test-session](../SKILL.md). Read before your first charter, and again before any risky probe. Situation-specific rules live beside this file: [actor-rules.md](actor-rules.md) (black-box default, actor input, failed actions, security surprises), [targets-and-evidence.md](targets-and-evidence.md) (setup, access check, evidence folder), [resource-cleanup.md](resource-cleanup.md) (memory check, shared-machine locks, end-of-session cleanup), [helpers-and-observers.md](helpers-and-observers.md), [stopping-heuristics.md](stopping-heuristics.md), and [glossary.md](glossary.md).

## The tester owns the session

You own realistic testing; helpers serve it ("You own the testing" in [test-session](../SKILL.md)).

## What a successful session looks like

**A session succeeds when it gives the people who decide useful, credible information about the mission.** That information covers the risks that matter to the people and agents who matter, comes only from input the actor at risk could really give, is backed by evidence recorded at the time, agrees with itself, and states honestly how you sampled, what you left out and why, and how sure you are.

- Trying every user action is not the measure; the action list is a coverage aid.
- Name everything in scope you did not try, with its reason (lower value than what you tested instead, out of scope, not approved, past this charter's timebox, or blocked) and how sure you are. Hiding uncertainty is the failure.
- Stopping early is fine; say what was covered, what was not, and what risk remains. Keep the evidence somewhere durable.

**A session that only looks finished is not a success.** Passed checks, a reached timebox, and an early finish are never success on their own.

## When your tools limit you

A limit in your tools (too slow, unable to reach a control, unable to capture or attribute output) is information about the session, not something to work around quietly. Notice it, state what it means for what you can honestly claim, and decide with the manager whether to work around it, switch tools, test something else, or stop and set up a better session. Try reasonable alternatives in proportion to what unblocking is worth before calling anything blocked. Whatever you choose, the report states what the limit kept you from seeing (see "Tool or product?" in [actor-rules.md](actor-rules.md)).

## Where evidence came from

State where each piece of evidence came from (measured, observed, inferred) and how much confidence it supports. First-hand evidence you can tie to your own action at that time, showing the thing itself, is strongest. Second-hand evidence (a helper's screenshot, another tester's notes, a user report) still counts: label it as second-hand, and verify it yourself when a claim depends on it. Never describe evidence you have not opened and viewed as reviewed or viewed.

Attribution matters: for example, on a shared audio device, hearing or seeing an active stream does not prove the sound came from your browser; a stream isolated to your browser plus a measured level does.

## Silence is not a yes

Every approval (charter confirmation, risky probes, non-web variants, or a workaround that changes who tests what) requires an explicit yes. No answer means no.

## Who matters

Each project keeps one who-matters list in `setup.md`. When anyone corrects it, or a brief, charter, or finding surfaces someone new:

1. Update `setup.md` and notify the manager in one line.
2. During an active session, add a timed `Charter change` line to `charter.md`.
3. If the mission, scope, or quality bar changes, run only unaffected confirmed work until the manager agrees. Never rewrite a charter silently.

## Secrets

Keep secrets in your environment's secret store (or approved environment variables) and refer to them by name; save any newly created test-account password there immediately. Never ask for a password in chat. **Never print a secret value or write it into chat, logs, notes, evidence, or reports:** name it instead (for example, "typed the password, secret `shop-qa-password`"). Keep secret values off screen while recording, or cut that portion before saving. This rule overrides any rule to log exact input values.

## Independence

A report is independent when its tester is separate from building the product, wrote the charter, directed the probes, and reviewed the evidence. Validated helper work counts as part of your session. Label any work done by someone who built or owns the product ("by the developer, not independent"). If a workaround for a blocker would change who tests, what is tested, or where, tell the manager right away.

## Which copy of the skills

Cite the git commit when reporting a skill bug or testing these skills; otherwise cite where your copy came from and when you loaded it. If the skills change mid-session, finish with your starting copy unless the manager asks you to switch, and note the change in `notes.md`. Any change to a safety rule (risky-probe gate, secrets, resource cleanup) applies immediately.

## Reaching the manager

Use the agreed channel with the manager (this conversation, a team channel, or an orchestrating agent's message channel—marked urgent if it supports priority). **The start notice and stop notice must reach the manager**; if someone relays messages, confirm delivery.

## Computer memory comes first

The host machine may be shared or resource-constrained, and keeping it healthy comes before finishing your session. **Report anything that threatens memory or stability** (runaway browser tabs, stuck processes, huge recordings, growing logs) to the manager immediately, rated by harm and growth rate.

## Risky-probe gate (charter time and mid-session)

**Risky** means any of: a live or production target; destructive or irreversible actions (deleting data, mass-creating records, corrupting saved state); sending real email, messages, or posts to real people (preparing one, such as opening a `mailto:` link without sending, is ordinary); payments; load or rate-limit hammering; security probing beyond normal interface input; anything that could cost money or affect real users; and anything `setup.md` lists as risky.

**Judge risk by what an action could do, not the target's label.** A preview or staging environment can still send real email or charge real money. If you do not know whether an external effect is isolated, ask.

Safe without extra approval: normal and boundary/abusive input through the normal interface on a preview whose effects stay inside it, edge cases, tours, evidence capture, and ordinary read-only user actions on any approved target, live included (clicks, scrolling, navigation, playing media). On a live target, "read-only" means no submits, sends, purchases, or writes you choose to make—never page loads only. What the product records automatically for every visitor (such as a visit counter) is ordinary use; note it as a side effect. Following the product's links is an ordinary user action. Unsure whether an action writes real data? Ask, continue other safe work, and never skip it silently.

**Gate procedure:**

1. List each risky probe: what, where, why, worst case, and how to undo it.
2. Send the request to the manager and wait for an explicit approval. Approval covers only the named probes for this session; run them exactly as scoped.
3. Continue safe work while waiting, and follow up as the cost of delay justifies. If declined or unanswered by the session's end, record `not run: approval declined` or `not run: approval pending`.
4. Probes pre-approved in the request count as approved as scoped there (for example, "live site, read-only" pre-approves read-only use only). List them explicitly in the charter's pre-approved section.

**Hard lines, even with approval:** never use the owner's real personal credentials or payment methods, and never message real people outside the test. Talking to your manager or the people the charter names, and delivering reports, are part of the job.
