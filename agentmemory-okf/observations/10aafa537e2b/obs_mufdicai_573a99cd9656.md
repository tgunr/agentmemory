---
type: FileRead
title: Read run_inbound.py idle dispatch and FIFO orphan rescue
description: Lines 1223-1282 of the Hermes agent gateway inbound runner
resource: agentmemory://observation/obs_mufdicai_573a99cd9656
tags: ["Hermes agent gateway", "idle command dispatch", "skill slash commands", "FIFO queue recovery", "executor with contextvars", "orphaned events", "fileread"]
timestamp: 2026-09-24T10:12:43.573987+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

This read covered the gateway's idle command dispatch and orphaned FIFO overflow recovery. The code shows a performance fix moving skill-slash rewriting off the event loop and a recovery path for events lost when post-turn drain skipped promotion. These details are relevant to understanding inbound message ordering, command handling, and queue recovery.

## Facts
- Read /Users/davec/.hermes/hermes-agent/gateway/run_inbound.py with limit 60 and offset 1223.
- _hm_dispatch_idle_commands resolves and dispatches slash commands on the idle path; rewriting commands fall through to the agent.
- Skill-slash rewrite is disk-bound (cold skill scan, skill file loads, and an unavailable-skill rglob over every skills directory) and uncached on first hit; it was moved to _run_in_executor_with_context to avoid holding the loop past the liveness watchdog issue #111091.
- _hm_rescue_orphaned_fifo handles sessions that went idle with a populated overflow because post-turn drain never promoted the events, such as a compression-demoted follow-up; the oldest orphan runs as the current turn and the incoming event is queued behind the chain.
- The FIFO orphan rescue is issue #99882 and is skipped for control commands and internal events.
- Implementation uses _delivery_adapter_for, _rescue_orphaned_overflow, and _enqueue_fifo, and preserves the rescued event's source so reply anchors and thread metadata point to the message being answered.
- Pre-claim failures are logged at debug level with the message "FIFO orphan rescue pre-claim failed".

## Concepts
- Hermes agent gateway
- idle command dispatch
- skill slash commands
- FIFO queue recovery
- executor with contextvars
- orphaned events

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run_inbound.py`

_Importance: 3 · Confidence: 1_
