---
type: CommandRun
title: Backed up Hermes config and turboquant-mlx switch script
description: Pre-change safety backups completed successfully
resource: agentmemory://observation/obs_mta71ut6_4631562bd9ec
tags: ["configuration backup", "shell script backup", "turboquant-mlx", "Hermes profile", "commandrun"]
timestamp: 2026-08-26T14:33:23.512540+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 3
confidence: 1
---
# Summary

Safety backups were created for the Hermes profile config and the turboquant-mlx switch script before a change. The command completed successfully and also confirmed several prior tq_switch.sh backups.

## Facts
- Terminal command exited with code 0 and printed "backups done".
- Created /Users/davec/.hermes/profiles/default/config.yaml.bak.tqfix.20260826_093323, 5800 bytes, mode -rw-------.
- Created /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh.bak.20260826_093323, 2544 bytes, executable mode -rwxr-xr-x.
- Existing backups found: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh.bak.1787624003 (1847 bytes, Aug 24 21:13), /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh.bak.1787625553 (1847 bytes, Aug 24 21:39), and /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh.bak.1787626072 (1847 bytes, Aug 24 21:47).

## Concepts
- configuration backup
- shell script backup
- turboquant-mlx
- Hermes profile

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml.bak.tqfix.20260826_093323`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh.bak.20260826_093323`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh.bak.1787624003`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh.bak.1787625553`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh.bak.1787626072`

_Importance: 3 · Confidence: 1_
