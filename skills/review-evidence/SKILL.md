---
name: review-evidence
description: >-
  Conduct a sceptical evidence review after a QA session stops and before
  reporting any status or findings: inspect artifacts behind every claim,
  compare before and after, audit helper transcripts, scan machine logs, verify
  record consistency, and clean up.
---

# Evidence review (before any status or report)

Part of [test-session](../test-session/SKILL.md)—open that first if you came here directly. You own this phase. Rules for every phase: [session-rules.md](../test-session/references/session-rules.md).

You are here once the `Stopped because:` line ("Before you stop" in [run-test-session](../run-test-session/SKILL.md)) is written in `notes.md`; if it is missing, write it first because this review audits claims against it. Next: [write-test-report](../write-test-report/SKILL.md). You may reopen a driver or local server temporarily to gather missing evidence or compare against a baseline.

The checks below are the minimum. Review as a sceptic hunting for surprises: inspect everything behind every claim yourself, sample the rest by risk, and disclose honestly everything you did not view. Take the time the session's evidence warrants; there is no fixed duration.

## Check the evidence

1. **Inventory every artifact first** (list every evidence folder—for example `shots/`, `video/`, `audio/`, logs) into `notes.md` as your review list. Then open and view the evidence yourself. Always open everything behind every finding and status claim and mark it viewed on the list; sample the rest in proportion to mission, risk, and uncertainty (for a visual mission, that may mean all of it). Never rely on what a helper labelled "key".
   - A contact-sheet tile counts as viewed only if it is readable at that size. Open full-page captures, small text, and anything suspicious at full resolution.
   - Inspect each image as the charter's user would, checking:
     1. Anything clipped, overlapping, misaligned, cut off, blurry, mis-coloured, inconsistent, or unfinished.
     2. Text that is missing, truncated, duplicated, or misplaced.
     3. Whether the filename/label actually matches the state shown.
   - Inspect key recordings for real: check duration (for example with `ffprobe`), then extract and view frames at the moments your claims rely on (or inspect playback directly). "Decodes cleanly" is not a review.
   - Any artifact a tool limit prevented you from inspecting goes under `Not reviewed` ("When your tools limit you" in [session-rules.md](../test-session/references/session-rules.md)).
2. **Compare with "before"** (live site, main branch, earlier release, or prior session captures) for unintended changes a user would notice. If no baseline exists, state that in the `Evidence reviewed:` line.
3. **Read raw transcripts and script logs**—not summaries—for your own drivers and any helpers. Check for:
   1. Dropped observations and claims stated more confidently than their evidence supports.
   2. Severity flip-flops and guessed routes.
   3. Claimed checks that were never actually driven.
   4. **Actor-input audit:** for every finding, verify the actor could genuinely give that input through real means ([actor-rules.md](../test-session/references/actor-rules.md)). If not, retry it as the actor would. Forced or hostile input stands only under the charter's gated security rules; otherwise record it in `notes.md` as not a finding and why. Never drop a surprise security observation.
   5. **Prove-it-twice audit:** confirm every `reproduced` bug has independent second-mechanism or out-of-band confirmation; downgrade anything not proven twice to `unverified` rather than dropping it.
   6. Zero-input findings have the actor `"anyone who views or fetches it"`.
   7. Any failure your tool hit is reported with competing product, tool, and environment hypotheses and the evidence for each ("Tool or product?" in [actor-rules.md](../test-session/references/actor-rules.md)).
4. **Verify ownership and skill adherence:** compare the skill log in `notes.md`, your own run log, and each helper's transcript against the ownership statements you plan to make in the report. If a phase skill was skipped, ownership was handed off, or a helper did not load its named skill, state that plainly in the report.
5. **Scan machine evidence:** browser console warnings as well as errors, failed or slow network requests, 404s and missing assets, stderr and non-zero exit codes, dev-server output, install/build warnings, test or lint output, crashes, hangs, and memory growth.

## Risks and surprises

6. **Note build-team risks** from what you observed, the change description, and (only when the charter names them as an oracle) the diff or source ([actor-rules.md](../test-session/references/actor-rules.md)). Label any code-based point as inference. Watch for examples such as:
   - Behaviour diverging from the change description, or changes outside stated scope.
   - Skipped tests and their reasons, or noisy warnings.
   - Fragile setup (retries, non-standard ports, manual workarounds) and flakiness across runs.
   - Dirty working tree or stray generated files.
   - Areas that look brittle or easy to regress.
7. **Log every surprise and write the `Evidence reviewed:` line.** Route every new surprise per [write-bug-report](../write-bug-report/SKILL.md); never drop it. Confirm `notes.md` is in chronological order with late entries marked and zero reconstructed timestamps. Write one clear line:
   ```text
   Evidence reviewed: <counts and scope>; transcript read, console/network/logs checked. Reviewed fully: <...>. Sampled: <...>. Not reviewed: <...>. Fit: <one clause on why this matches the mission>.
   ```
   - **`Not reviewed:`** list every artifact on the review list you did not open—by exact path or by folder and count (for example, `audio/: 4 wavs, none opened`). Write `Not reviewed: none` only when you opened every artifact.
   - **`Fit:`** one clause explaining why the review depth fits the session (for example, `all 6 shots and both clips' key frames; small session`).
   - If nothing was viewed, write `nothing viewed`—never phrase it to imply a sample.
   - If an artifact behind a claim was not opened, open it now or narrow the claim to what you actually saw.

## Check the record agrees with itself

8. **Cross-check notes, bug entries, claims, and counts against the raw files:** pull every count, quote, and timestamp from disk rather than memory; confirm every bug matches its cited evidence, every area status matches what was actually covered, and every cited path resolves to an existing file (full paths, never globs or ranges). Fix or flag every mismatch. Re-run this exact check on `report.md` before delivering it.

## Clean up

9. **Run end-of-session cleanup** ("At the end of every session" in [resource-cleanup.md](../test-session/references/resource-cleanup.md)), including any driver or server you reopened during this review.

If this review could not be completed or could not reach evidence behind a claim, write `evidence review incomplete: <what>` for those areas and reflect it in their summary status.

Never mark an area green because requested checks passed without reviewing its evidence.
