# Environment readiness (proving your tools)

Part of [write-charter](../SKILL.md). Open during step 8 ("Plan and get resources") when running on a new host, after a machine restart, or before a session needs a browser, interactive CLI, screen recording, or audio capture that has not yet been proven on this host.

Your reports are only as trustworthy as your evidence: an honest capture of what a real actor sees, runs, or hears, at a time you can trust, without destabilising a host others may share.

## Capabilities to prove (only what the mission needs)

1. **Host health and cleanup:** check free memory and establish a sensible safety margin before launching heavy tools (if no margin is set in house rules, measure one harmless browser page and short recording, stop them, and note a margin above that). Follow [resource-cleanup.md](../../test-session/references/resource-cleanup.md) for PID tracking, shared locks, and cleanup.
2. **Evidence root:** confirm where session folders live (see [targets-and-evidence.md](../../test-session/references/targets-and-evidence.md)).
3. **Real input driver:** prove you can drive the product the way its actors do—for example, a real visible browser (or Playwright with real keystrokes and visible-control clicks) at desktop and phone viewports with touch; a shell with pty support for interactive CLIs; or a real HTTP client for APIs.
4. **Trustworthy capture and clock:** when testing interactive UIs where timing or motion matters, prove you can capture screenshots and (where available) screen recordings with a trustworthy clock, and verify playback plus frames yourself (not just `ffprobe` exit status).
5. **Attributed sound (only when the product makes sound):** prove sound capture from the actual browser or app you will test with—never a synthetic tone sent straight to a speaker—so you can attribute audio to your session.

## How to prove and record them

1. **Reuse stable proofs, re-check transient state.** Check house rules and `<evidence folder>/environment-notes.md` first. If recent verified notes exist (someone inspected the proof artifacts, not just a summary), reuse stable proofs (recording command, viewport setup, sound path) and re-check only what changes between runs: free memory, shared locks, and a quick smoke check. Re-prove everything after a host restart or when notes are stale or unverified.
2. **Test on something harmless you control** (a blank page, a tiny local HTML file playing a sound, a scratch directory for CLI commands)—never on a real product nobody asked you to test. Keep proof artifacts in `<evidence folder>/environment-readiness/<YYYY-MM-DD>-<your-name>/` (created with plain `mkdir`) alongside a short `notes.md`.
3. **Never pretend a missing tool works.** A failed proof or missing capability is a recorded gap: note what you tried, tell the manager, and either get the capability or agree a narrower charter.
4. **Update `<evidence folder>/environment-notes.md`** with the evidence root, memory margin, proven commands/drivers (with proof folder path), and any remaining gaps so later sessions do not start from scratch. Machine-level changes belong to the host's owner, not an external requester.
