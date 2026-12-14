# Notes template

Used by [run-test-session](../SKILL.md) step 2 and [write-bug-report](../../write-bug-report/SKILL.md). Copy into the session folder as `notes.md` and fill in as events occur. Report template: [templates.md](../../write-test-report/references/templates.md). Adapted with credit from Dan Ashby (https://github.com/danashby/Exploratory-Testing-Skill).

## notes.md (running, timestamped)

Stamp each line from a real clock call (step 2 of [run-test-session](../SKILL.md)).

```markdown
09:02:10 [clock] rec-01 started at 09:02:10 (video time 0:00 = 09:02:10)
09:02:40 [action] opened <url>; expected <x>; saw <exact text or state>; load felt ~3s
09:04:05 [odd] button label flickers on hover; unsure if bug. shots/03-flicker.png
09:06:30 [bug?] 10k-char name accepted, page layout breaks. shots/04-longname.png, rec-01 @ 04:20
09:07:00 [next] trying same input in profile edit, since bugs cluster

## Skill log

- <phase> · <skill opened> · <time>

## User actions in scope (coverage list)

- <action> @ <target setting>: tried 09:06 (to its end), result, evidence; or not tried: <reason: lower risk, past this charter's timebox, blocked>

## Blocks and workarounds

- <time> blocked by <what>; tried workaround <what>; result <what it let me reach> (original failure still stands)

## Plan changes

- <time> switched from <breadth/depth/line of work> to <...> because <what you saw>

## Side effects of ordinary use

- <example: the visit counter goes up by one per page load>

## Bugs

BUG-01: <entry in the write-bug-report format, written once in full when found; later lines only add to it>

## Claims ledger

BUG-01 time 09:06:30: video-verified (rec-01 @ 04:20); out-of-band state checked in <store/log>
```
