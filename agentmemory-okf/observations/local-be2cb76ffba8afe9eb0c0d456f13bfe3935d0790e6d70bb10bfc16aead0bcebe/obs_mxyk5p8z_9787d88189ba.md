---
type: CommandRun
title: Kanban dispatcher stuck due to blocker_auth across Hermes logs
description: Terminal grep of /home/davec/.hermes logs for spawn/auth failure patterns
resource: agentmemory://observation/obs_mxyk5p8z_9787d88189ba
tags: ["kanban dispatcher", "blocker_auth", "worker spawning", "Hermes logs", "profile health", "commandrun"]
timestamp: 2026-12-22T10:25:35.507285+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

A terminal grep command searched Hermes log files for spawn and auth-related error patterns and found repeated "kanban dispatcher stuck" warnings across gateway.log, agent.log, and errors.log. The warnings indicate the ready queue has been non-empty for 6-31 consecutive ticks with zero workers spawned, consistently held back by blocker_auth. This points to an authentication or profile health issue preventing worker spawning in the Hermes system.

## Facts
- Command searched logs/gateway.log, logs/agent.log, logs/errors.log for spawn_failed, respawn_guarded, blocker_auth
- Found repeated warnings: "kanban dispatcher stuck: ready queue non-empty for X consecutive ticks but 0 workers spawned. Last tick held back: blocker_auth=***"
- Timestamps span 2026-12-22 03:56:06 to 04:21:41, with stuck duration growing from 6 to 31 consecutive ticks
- Matching entries appear at gateway.log lines 11799-11847 and corresponding agent.log lines
- errors.log contains matching entry starting at line 7636
- Log message advises: check profile health (venv, PATH, credentials) and run `hermes kanban list --status ready`

## Concepts
- kanban dispatcher
- blocker_auth
- worker spawning
- Hermes logs
- profile health

## Files
- `/home/davec/.hermes/logs/gateway.log`
- `/home/davec/.hermes/logs/agent.log`
- `/home/davec/.hermes/logs/errors.log`

_Importance: 5 · Confidence: 1_
