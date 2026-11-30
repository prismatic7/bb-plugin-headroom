# Know how much context is left

Every long thread runs out of context window at the worst moment — mid-refactor, with the plan still in the agent's head. Headroom tracks that budget and tells the agent when to summarise or start fresh.

## Tool

`headroom_status` reports the provider's context window, the estimated tokens a thread has used, the remaining headroom, and a green / yellow / red recommendation. The estimate is deliberately rough — message count times an average size — because BB exposes no token counter. It is a smoke alarm, not a meter.

Call it before a large batch of work, or when a conversation has been running a while.

## Background monitor

The plugin listens for thread lifecycle events, keeps a per-thread message count, and logs a warning or a critical alert when a thread crosses your thresholds. Nothing is written into the conversation: the signal lands in the plugin log, where you or a supervising agent can see it.

## Settings

- `warningThreshold` (default 70) — percentage of the window at which to warn.
- `criticalThreshold` (default 85) — percentage at which to raise a critical alert.

## What it does not do

It does not compact anything itself, and it does not stop a turn. Compaction is the host's job; headroom's job is to make the budget visible before it is gone.
