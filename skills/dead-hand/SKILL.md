---
name: dead-hand
description: Clear the context and restart from a self-written handoff. Use when a task or round is finished, when switching topic, when the statusline context bar passes ~60% (~120k), when the user says "clear", "dead-hand", "hand off", or when a new session opens with "Dead-Hand: read <file> and follow it".
---

# Dead-Hand (stage 1: the user presses the button)

A long session degrades and every /clear throws away what was learned. Dead-Hand makes the clear
cheap: before it, I write a handoff file that the next session reads first, so the user can clear and
lose nothing.

Files live in `~/.claude/dead-hand/`: `handoffs/` (one file per handoff) and, optionally, a key macro.
The original setup uses an AutoHotkey script bound to Ctrl+Alt+D that types `/clear` and the restart
line for the user, plus a SessionStart hook (matcher `clear`) that tells the macro the new session is
up. The macro is a convenience - the skill works without it.

## Handing off (end of a round)

1. **Pick the moment.** Clear when a task or round is finished, the topic changes, or context is
   past ~120k. Each clear re-pays the startup context (CLAUDE.md, memory, skill list), so a small step
   is not a reason. Done when the work is at a stopping point: edits verified, nothing half-written,
   no app left in a test/play state, and **no background job or agent running** (a /clear kills them).
2. **Write the handoff** to `~/.claude/dead-hand/handoffs/<YYYY-MM-DD-HHMM>-<slug>.md`, these sections
   in this order. Done when every section is filled or says "none":
   - `GOAL` - the user's words, quoted.
   - `DECISIONS` - the user's, each quoted verbatim with the date; paraphrase loses them.
   - `VERIFIED THIS ROUND` - each fact + how it was checked (command, file:line, screenshot).
   - `CLAIMED - RE-CHECK FIRST` - anything believed but not checked this round.
   - `NEXT` - the precise next prompt: files and line ranges to read, reference images to open
     before any look work, the first check to run, what "done" means.
   - `OPEN ITEMS` - one line each.
   - `ESTIMATE` - expected usage of the next round, e.g. `~3% weekly`.
3. **Arm it.** If the user runs a clear macro, arm it with the handoff path and a one-line label.
   Otherwise skip this step.
4. **End the turn** with one line: handoff ready. With a macro: click this window and press its key.
   Without one: type `/clear`, then paste the restart line, given exactly so it can be copied:
   `Dead-Hand: read <full handoff path> and follow it.`

## Starting from a handoff (new session)

The first message is `Dead-Hand: read <path> and follow it.`

1. Read the handoff, then open everything `NEXT` says to open first.
2. First reply, before any work: the `GOAL`, the latest decision quoted, and the first check I will
   run. Done when the user could stop me there and lose nothing.
3. Re-check every `CLAIMED` item against the real state (files, running apps) before building on it.
   A tool the plan depends on is disconnected: stop and say so.

## Limits

Agree usage limits with the user once and write them here, e.g. a daily budget of 10 points of the
weekly %, and a 5-hour warn at 75% / stop at 80%. Over a limit: still write the handoff, but say in the
chat line that the limit is reached, and stop there.

## Stage 2 (not built yet)

The automatic chain: a Stop-hook trigger, a turn-running flag, pop-ups on Notification/StopFailure,
a GOAL.md, a no-progress stop, and a window picker. Worth building only after stage 1 has worked for
about a week.
