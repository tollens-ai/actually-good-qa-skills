# Project setup

Part of [write-charter](../SKILL.md). Run once when a project has no `setup.md`. Every charter rests on knowing who decides, what the target is, who matters, and what is risky—settle those once rather than rediscovering them each session. Pull answers from the brief, house rules, or user docs, and ask the requester only what remains unclear.

1. **Manager:** who confirms charters and approves risky probes. An already-recorded manager takes precedence over a new requester (forward the request); otherwise use house rules, else whoever sent the request.
2. **Target:** this request's target and any default environment (for example staging or preview).
3. **Who matters:** who uses, pays for, supports, runs, or relies on the product, and who gets hurt if it breaks—including agents (see "What is a bug" in [what-is-testing](../../what-is-testing/SKILL.md)). Mark guesses and send the list with the charter for confirmation.
4. **Default quality goals and usual out-of-scope items:** each charter can override these.
5. **Suggested target settings:** derived from who matters and the main risks (for example desktop and mobile viewport, signed out, terminal width, or no-JavaScript crawler).
6. **Risky actions:** start from the defaults in "Risky-probe gate" in [session-rules.md](../../test-session/references/session-rules.md) and ask what else is risky for this project.
7. **Delivery channels:** where reports go (the manager or an agreed path/channel) and where skill feedback goes, if house rules name a maintainer.
8. **Create the project folder** `<evidence folder>/<project>/` (see "Evidence folder" in [targets-and-evidence.md](../../test-session/references/targets-and-evidence.md)) and write `setup.md`, marking any guesses.
9. **Prove project-specific tools** (such as a native-app driver, CLI binary, or test device) following [environment-readiness.md](environment-readiness.md) and step 8 of [write-charter](../SKILL.md).
