---
type: CommandRun
title: Tested /am status and /am search commands
description: HermesCLI agentmemory integration smoke test
resource: agentmemory://observation/obs_mt4j1cw5_31788f4c3ce1
tags: ["agentmemory", "HermesCLI", "am CLI", "commandrun"]
timestamp: 2026-08-22T15:22:18.626770+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

The test instantiated HermesCLI and invoked two agentmemory commands. Status confirms the service is healthy, but the search invocation was not parsed correctly by the am CLI, indicating a command construction issue.

## Facts
- `/am status` succeeded: agentmemory service status is ok, vector size is 1985, viewerPort is 3113, viewerSkipped is false.
- Indexed counts for kilo and hermes were reported as unknown/approximate.
- `/am search deploy healthcheck` failed with am CLI usage error: invalid choice `search deploy healthcheck` for cmd.
- The overall terminal command exited with code 0.

## Concepts
- agentmemory
- HermesCLI
- am CLI

_Importance: 5 · Confidence: 1_
