---
type: Search
title: Search slash-commands.md for 'moa'
description: Content-mode search of Hermes CLI slash-command reference returned 42 matches, with visible context around lines 50-59.
resource: agentmemory://observation/obs_muuvci49_2a5f7adde874
tags: ["Hermes slash commands", "CLI reference search", "SQLite backup API", "persistent goals", "session heartbeats", "recurring prompts", "search"]
timestamp: 2026-10-05T06:28:36.917818+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 2
confidence: 1
---
# Summary

A content search of the Hermes slash-command reference for moa produced 42 total matches but the visible first page focused on command documentation around lines 50-59. This is useful for locating CLI behavior around snapshots, queueing, steering, goals, heartbeats, and loops. The result is truncated, so later matching lines were not captured in the observation.

## Facts
- Tool was search_files with path /Users/davec/.hermes/hermes-agent/website/docs/reference/slash-commands.md, pattern moa, limit 10, context 10, output_mode content.
- total_count was 42; results are path-grouped with a file path followed by indented line-number and content rows.
- Displayed context covered lines 50-59 of slash-commands.md, including slash commands /snapshot, /stop, /queue, /steer, /goal, /subgoal, /heartbeat, /loop, /refine, and /review; output truncated after /review.
- /snapshot creates or restores state snapshots and uses SQLite backup API; restore refuses when another process holds the database open to avoid corruption.
- /queue queues a prompt for the next turn and supports list, edit, rm, move, clear, and force-queue via /queue add.
- /steer injects a mid-run note after the next tool call by appending to the last tool result; /goal sets a persistent goal judged across turns with default max_turns 20 and survives /resume.
- /subgoal appends criteria to an active goal; /heartbeat runs recurring session prompts with a 60s minimum and coalesces missed ticks; /loop supports recurring prompts with --times and --until judge-stop options.

## Concepts
- Hermes slash commands
- CLI reference search
- SQLite backup API
- persistent goals
- session heartbeats
- recurring prompts

## Files
- `/Users/davec/.hermes/hermes-agent/website/docs/reference/slash-commands.md`

_Importance: 2 · Confidence: 1_
