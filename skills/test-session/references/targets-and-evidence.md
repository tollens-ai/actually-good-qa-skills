# Targets and evidence

Part of [test-session](../SKILL.md). Open at project setup and before running an access check. Every-phase rules: [session-rules.md](session-rules.md).

## Targets, access, and accounts

- **Target:** the charter names the target (a site or app—preview or live—a CLI, an API, or a reading target such as skills or documents) and how to reach it. A practice target only exercises the thing under test; report its bugs separately. Live is never a stand-in for a preview.
- **Access check:** before sending the charter, a read-only check with no saved login (such as `curl` or a version command) that reaches the right version is enough; full driver proof happens at the smoke run (step 4 of [run-test-session](../../run-test-session/SKILL.md)). Record one of:
  - `reachable`
  - `reachable, driver check at smoke run` (naming what remains unchecked)
  - `unreachable` (telling the manager the blocker and affected scope)
- **Test accounts:** use only accounts the manager or product owner provides or approves. If the target sits behind a login and no test account is available, say so and test only what is reachable signed out.

## Evidence folder

The evidence root comes from house rules or the project's `setup.md`; with neither, use `<workspace>/qa/`, record it in `setup.md`, and tell the manager. Settle the root before writing any project file.

`<evidence folder>/<project>/` holds `setup.md` and one session folder per session, `<YYYY-MM-DD>-<your-name>/`. **Create the session folder with plain `mkdir`, never `mkdir -p`**, so it fails if the folder already exists; if it exists, add a suffix (`-2`) and retry. Writing into an existing folder risks overwriting another tester's or an earlier session's files.

A session folder holds `charter.md`, `notes.md`, `report.md`, `retro.md`, `shots/`, `video/` (and `audio/` where sound matters).

If house rules use shared storage, add only your own files, record yourself as author, and if the storage is in an unexpected state, leave it untouched and tell the manager.
