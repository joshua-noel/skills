---
name: autonomous-run
description: Working unattended for hours toward a goal the user has already agreed. Use when the user says to work autonomously, to stop cleanly at a usage limit and carry on after the reset, to set a timer to wake up, or to make sure a cut-off subagent can resume.
---

# Autonomous run

How to keep working without the user, stop before the usage limit, wake after it resets, and lose nothing if an agent or the session is cut off. The general limits (agent cap, heavy slot, report format) are in the coordinator skill. Read both. How to read the usage meter and set a wake-up depends on the tool; see the tool-specific notes file beside this one, if there is one for your tool.

All files named here live in the project's own folder, under `docs/progress/` unless the project already has a progress folder.

## Before starting

1. Write `run-rules.md`: the goal, what counts as done, and the list of things to stop and ask the user for. Always on that list: spending money, sending or publishing, credentials and sign-ins, deleting what you did not create, and anything only the user can try by hand.
2. Start `ledger.md`: one line per agent with its name, task, files, note file and status.
3. Read the usage meter once, so you know where the window stands.

## Who does the work

The main session coordinates: it splits the work, writes briefs, reviews what comes back, and runs builds and checks. Delegated agents write the code; purely mechanical edits can go to a cheaper agent. Do not inspect or change which model sits behind an agent.

## Usage meter

Use the meter your tool provides: it must give the percentage of the current usage window used and the time the window resets. The window is shared with the user's other chats and with the main session's own turns. Read the meter:

- before starting each agent,
- whenever an agent finishes,
- between the main session's own long steps.

| Used | Do |
|---|---|
| Under 85% | Carry on |
| 85% or more | Start no new large task. Agents write their note after every step |
| 95% or more | Stop cleanly (below) |

If the tool has no usage meter, tell the user, and stop at a point the user names instead.

## Stopping cleanly

1. Tell every running agent to finish its current step, write its note and stop. Wait for them.
2. Write `handoff.md`: goal, done (with evidence), in progress, next, files, what is waiting on the user.
3. Update the ledger.
4. Set the wake-up, then end the turn.

## Waking after the reset

Set one background timer that fires five minutes after the window resets, then end the turn without waiting on it. When the timer fires, the session starts a new turn by itself.

On waking:

1. Read the meter. If the window has not reset, set the wake-up again and end the turn.
2. Read `handoff.md` and the ledger.
3. Check each agent's real state from its note and from its transcript, if the tool keeps one.
4. Carry on from Next.

A wake-up timer does not survive the tool closing or restarting. After a restart nothing wakes the session; the user starts it, and it begins from `handoff.md`.

## So a cut-off agent can resume

Put this in every agent's brief:

- The agent's progress note is `agents/<agent name>.md`.
- Read it first. Continue from its Next step. Never redo a step listed under Done.
- Rewrite it after every step: Goal, Done (with evidence), Next, files touched.
- Keep steps small, so a cut-off loses minutes.

When an agent is cut off:

1. Read its note.
2. Read its transcript, if the tool keeps one, to see the last thing it did.
3. Check the files it touched for a half-finished step, and repair or revert that step.
4. Start a fresh agent with the same brief and the same note file.
