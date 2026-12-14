# Resource cleanup

Part of [test-session](../SKILL.md). Open before starting a browser, dev server, or recording, before taking a shared-machine lock, and at the end of every session. The machine may be shared or resource-constrained, so leave it as you found it.

## Before and during a session

1. **Check available memory** before starting heavy tools (for example `free -m` on Linux, `vm_stat` on macOS). If free memory is below the margin noted in environment readiness (or house rules), tell the manager and hold. Prefer a remote or dedicated runner for long or heavy runs.
2. **Track every background process you start** (recorder, logger, dev server, headless browser): write its PID file in the session folder (for example `video/rec-01.pid`) and log it in `notes.md`. Any helper script you write must stop its child processes on exit, including on error. Close tabs you open when done with them.
3. **Shared-machine leases or locks:** if your host or house rules use a lease or lock for shared resources (display, browser, audio, device), acquire it under `<your-name>-<session-folder>` so concurrent sessions never release each other's lock, and release it by lock ID or that exact name. If waiting for a lock, log start and end in `notes.md`, do safe work meanwhile, and tell the manager if the wait threatens the mission.
4. **Stop only your own processes, by PID**—never by a process name or pattern another session or the user could share. Report unrelated runaway processes that threaten memory.
5. **Manage helpers cleanly:** run only helpers you own and track, within host capacity, and stop each when it finishes.

## At the end of every session

Run this after the evidence review and before delivering the report—and also whenever you stop early, fail, or time out:

1. For each PID file you wrote, stop the process cleanly (send `SIGINT` to recordings so media files finalize cleanly) and verify it exited. If the PID was a wrapper shell, locate the real child process by your output file's full path and stop it by PID. Close any browser automation contexts. Do this before releasing any lock.
2. Close the browsers and tabs you opened (leaving at most one blank tab if a persistent browser stays open).
3. Delete scratch files you created outside the evidence folder (temporary downloads, scratch builds, extracted video frames).
4. Keep `charter.md`, `notes.md`, `report.md`, `retro.md`, `shots/`, cited clips, and anything the brief requires; delete unused raw recordings to free disk space.
5. Release any shared-machine lease or lock you acquired.
6. Check free memory again and write one `Cleanup done:` line in `notes.md` (each tracked PID and whether it exited, what you deleted, memory before and after). Copy that line into `report.md`, or send it to the manager if no report is written.
