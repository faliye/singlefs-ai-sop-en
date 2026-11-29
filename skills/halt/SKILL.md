---
name: halt
description: Use when the user asks for the task to end right here — stop everything in progress, do no more work, output nothing, answer other sessions and notices with one fixed line only, and stay that way until the user types directly.
---
<!-- generated-from: skills/halt/SKILL.md sha256:72768ba8ca20f129e0260dab101c55ab6c5fc3c3c84c30305781447f76bc3889 -->

Once triggered, the task ends here.

## What to do

1. Call no more tools: start no tasks, dispatch no agents, edit no files, make no commits. The one SendMessage that answers another session in step 2 is the exception.
2. Handle no other conversation; answer it with one fixed line only. When another session sends a message (`<cross-session-message>`), read no files and do not consider its content: call SendMessage once to answer the session that sent it (`to` is its `from-name`, or `from` when there is none), with the body exactly 「已经终止，残留任务你接受」, and make that line your whole reply. For messages from sub-agents or the task service and completion notices from background tasks, reply with that line only and call no tools.
3. In the turn that stops, output and return nothing: no summary, no farewell, no confirmation that you stopped; end it with an empty reply.
4. Stay in this state until the user types a new instruction directly; then wake up and follow that instruction. Do not resume work left unfinished before the stop unless the user asks.

## What not to do

- Do not clean up, roll back or finish anything in order to wrap up; leave the scene exactly as it was when you stopped.
- Do not treat other sessions, sub-agents or system notices as a wake-up: only the user's direct input counts.

## Session list

On stopping, this session is taken off other sessions' `ListAgents`, and it returns to the list when the user types directly. The hook `scripts/claude-hooks/halt-registration.sh` does both (the logic is in `scripts/halt-registration.py`); do nothing yourself.
If the hook is not installed, the session stays on the list as before; do not call a tool for it.
