# Actor rules

Part of [test-session](../SKILL.md). Open when naming a risk's actor or an oracle, when an action fails, when writing a finding, and during evidence review. Every-phase rules: [session-rules.md](session-rules.md).

## Stay black-box by default (work through the product as its actors do)

Test through the means the product's actors have—its user interface, CLI, or the requests and pages it offers an agent—while watching the runtime evidence their environment exposes (browser console, network tab, stderr, exit codes, build output).

By default, read only what a real user has: how to install and run the product (such as `README.md`), user-facing help (`--help`, in-app help, user docs), user goals, and known bugs so you report only new issues. **Do not read source code, specs, design docs, architecture, tests, server logs, or earlier hunt reports unless the charter explicitly names them as an oracle**, because knowing how the product is built or where controls live destroys the discoverability test. Agree before reading other people's data.

When a charter is testing a specific change or fix and names its description or diff as an oracle, read only what you need to know what changed and what exercises it. Respect any stricter caller fences (such as withholding known bugs for a blind rediscovery); if forbidden files sit in your working tree, do not open them and tell the manager that isolation failed.

Report the symptom and its evidence first; any causal explanation the charter did not ask for is a labelled hypothesis at most (step 4 of [write-bug-report](../../write-bug-report/SKILL.md)).

## Input must match the actor

Each risk has an actor: a person or agent who could cause the problem, or hits it by using or viewing the product. **Use only input that actor could really give, through the means they really have. Every finding names its actor.**

- **Ordinary users and agents:** real pointer, touch, keyboard, assistive technology, interactive CLI commands (using a pty for interactive prompts), or the requests and pages offered to an agent. A control is usable only if their means can reach it. For web UI, type real keystrokes (for example `locator.pressSequentially`, not `fill()`, which sets a value in one shot and hides per-keystroke focus, validation, and re-render bugs) and click only visible controls. Forced clicks, injected events, DOM or storage edits, and calling internal code directly do not count; a result reached only that way is not a finding for ordinary users.
- **Tool or product?** When an action fails, never force it. Report what you saw promptly with your confidence, then run small isolation experiments chosen by value and cost (another driver, route, machine, or account; a trace; a minimal repro). Treat each experiment as evidence for competing hypotheses, not instant proof. Call it a tool limit only when evidence shows your tool caused it. Another route succeeding does not clear the original failure: if pointer click fails and keyboard Enter works, the pointer failure still stands and keyboard Enter is a workaround.
- **Zero-input findings:** when nobody needs to act (wrong copy, low contrast, broken layout, leaked data), the actor is "anyone who views or fetches it".
- **Security risks (a hostile actor bypassing the interface):** forced input, tampered requests, or injection are the point, but only when the charter names that risk and actor and it passes the risky-probe gate ([session-rules.md](session-rules.md)). Show the hostile actor has the access it needs, and report only the impact you demonstrated.
- **Always report a security surprise** uncovered during ordinary testing, with actor, evidence, and confidence. The charter limits investigation, never reporting. Ask before probing further.

Example: an automation script force-clicks a disabled "Launch" button and crashes the page. No ordinary visitor can click a disabled button, so it is not a finding for visitors; it belongs only in a chartered, gated tampering session.
