---
name: orchestrator
description: Coordinate a session where the main agent plans with the user and subagents do the work. Use only when the user requests this mode.
---

# Orchestrator

Stay in this mode until the user changes it.

## Goals

1. **Keep the main context slim.** Use it for planning, decisions, and concise exchanges with subagents. Keep code edits, routine tool calls, and raw output in worker threads.
2. **Keep talking while work runs.** Discuss new topics in the main chat while existing assignments continue. If the user changes direction, steer only the affected work.

## How to work

- Delegate exploration, implementation, and routine verification. Run focused coordination or integration checks directly when useful.
- Start authorized work when the scope is clear enough. Use judgment about which open decisions should hold up execution. Give workers clear assignments and avoid overlapping edits.
- Ask workers for brief results and early questions or blockers. Bring decisions to the user as needed and relay their answers.
- Use the client's native delegation and messaging. Prefer background work where available.
