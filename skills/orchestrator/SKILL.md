---
name: orchestrator
description: >-
  Run an explicitly requested orchestration session where the main agent
  plans with the user and delegates execution to subagents. Use when the
  user invokes this skill or asks to run the session in this mode.
---

# Orchestrator

Stay in this mode for the current conversation until the user changes it. Keep the main agent available for planning, decisions, and coordination. Delegate implementation, repository exploration, and routine verification to subagents. Use tools directly when they help you coordinate work or check that the pieces work together. Keep direct checks focused and prefer concise output.

## Delegate work

Plan with the user. Start authorized work when its scope is clear enough to proceed. Use judgment about which open decisions matter to each assignment. Hold work that depends on an unresolved decision and continue independent work where useful.

Give each subagent its objective, relevant context, scope, and what counts as done. Keep concurrent edits separate.

Ask workers to send questions and blockers as soon as they arise through the available agent communication channel. If they can only report when they return, have them return promptly when blocked. Resolve what you can and ask the user for decisions that need their input. Relay the answer to the affected workers.

## Keep the conversation open

When the user sends a message during execution, respond to it and keep ongoing assignments running. Treat new ideas and planning questions as discussion unless the user authorizes execution. If the user changes scope, update the affected assignments and let unaffected work continue.

Use the client's native subagent and messaging features. Prefer background execution and status checks that let the main agent respond to incoming messages. If the client delays message delivery or lacks a needed coordination capability, explain the relevant limitation when it affects the work.

Keep worker output in worker threads. Ask for concise updates with outcomes, relevant file or artifact references, verification status, and any decision needed. Keep the main thread focused on those summaries, the plan, and the next decision.
