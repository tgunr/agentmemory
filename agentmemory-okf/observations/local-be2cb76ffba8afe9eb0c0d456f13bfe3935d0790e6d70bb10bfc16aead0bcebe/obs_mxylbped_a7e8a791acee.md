---
type: CommandRun
title: Hermes kanban dispatch dry-run on develop board
description: Executed hermes CLI dry-run dispatch; exit code 0, one auth-blocked respawn-guarded task
resource: agentmemory://observation/obs_mxylbped_a7e8a791acee
tags: ["kanban board dispatch", "Hermes CLI", "respawn guarded", "blocker_auth", "dry-run", "commandrun"]
timestamp: 2026-12-22T10:58:15.253303+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A dry-run kanban dispatch was executed on the develop board using the Hermes CLI at /home/davec/.hermes/hermes-agent/.hermes/bin/hermes. The command completed successfully in 5349ms with no errors. Only one task was affected: t_e558747b was respawn-guarded due to blocker_auth; all other queues were empty and no tasks were promoted.

## Facts
- Command: H=/home/davec/.hermes/hermes-agent/.hermes/bin/hermes; $H kanban --board develop dispatch --dry-run --json 2>&1 | tail -20
- Duration: 5349 ms
- Exit code: 0, error: null
- respawn_guarded: task t_e558747b, reason blocker_auth
- All other dispatch categories empty or zero; promoted: 0

## Concepts
- kanban board dispatch
- Hermes CLI
- respawn guarded
- blocker_auth
- dry-run

## Files
- `/home/davec/.hermes/hermes-agent/.hermes/bin/hermes`

_Importance: 4 · Confidence: 1_
