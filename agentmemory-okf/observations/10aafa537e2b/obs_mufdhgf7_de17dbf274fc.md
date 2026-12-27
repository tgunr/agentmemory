---
type: FileRead
title: Read inbound gateway orphan rescue and message dispatch
description: Inspected the tail of run_inbound.py around FIFO orphan recovery and incoming message handling.
resource: agentmemory://observation/obs_mufdhgf7_de17dbf274fc
tags: ["Python asyncio gateway", "FIFO queue orphan recovery", "message admission gating", "terminal decline latch teardown", "running session eviction", "exec approval /approve and /deny", "fileread"]
timestamp: 2026-09-24T10:12:02.272809+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 2
confidence: 1
---
# Summary

The read covered the inbound gateway code handling orphan overflow recovery and initial message dispatch. It shows strict admission before terminal-decline latch teardown and layered checks for running sessions, stale agents, and idle commands before agent execution. The excerpt ends mid-pipeline at an external-drain gate, so the remaining logic is unseen.

## Facts
- Read /Users/davec/.hermes/hermes-agent/gateway/run_inbound.py from line 1260 for 120 lines, covering orphan overflow rescue and the start of _handle_message.
- Orphan rescue calls _rescue_orphaned_overflow(_quick_key, _orphan_adapter); when it returns an event, the code enqueues the original event into the FIFO under _quick_key with the orphan adapter, replaces source with the rescued event source when present, preserves the internal flag, and returns the rescued event.
- If orphan rescue returns None, the original event, source, and internal flag are returned unchanged; any exception is logged as a debug FIFO orphan rescue pre-claim failure and the original event is returned.
- _handle_message first calls _hm_admit_event; a None result returns None, and the admitted event, source, and internal flag are used before an estop gate that can return a paused notice.
- The terminal-decline latch teardown is deliberately after admission and before profile routing, ignored-channel guard, plugin hooks, and user authorization so rejected events cannot clear a refusal for an active turn.
- This teardown is on the shared entry point used by every lane, including Discord interaction passthrough, which builds its own MessageEvent and calls handle_message directly; moving the teardown to the relay inbound handler would mute those turns.
- Before the busy-session fast path, _handle_message evicts leaked or reaped _running_agents slots, evicts a reaped agent if the session is still considered running, and otherwise delegates to the running-session handler; it then checks idle commands.
- Pending exec approvals are limited to /approve and /deny, with no bare-text matching so a conversational yes cannot execute a dangerous command.
- The excerpt is truncated at an external-drain new-turn gate involving .drain_request.json and _drain_control_watcher, so later pipeline logic was not observed.

## Concepts
- Python asyncio gateway
- FIFO queue orphan recovery
- message admission gating
- terminal decline latch teardown
- running session eviction
- exec approval /approve and /deny

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run_inbound.py`

_Importance: 2 · Confidence: 1_
