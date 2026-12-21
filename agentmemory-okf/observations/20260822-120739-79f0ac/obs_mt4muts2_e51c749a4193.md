---
type: CommandRun
title: Inspect Hermes quick commands and session_move.py references
description: Read develop profile quick_commands and grep all profiles for session_move.py usage
resource: agentmemory://observation/obs_mt4muts2_e51c749a4193
tags: ["Hermes profile config quick_commands", "YAML configuration", "session merge and move", "session transfer script", "commandrun"]
timestamp: 2026-08-22T17:09:12.383199+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 2
confidence: 1
---
# Summary

The command dumped the full develop-profile quick command definitions and then checked where session_move.py is referenced. It confirmed that session-merge and session-move point to a shared script used by multiple profiles, which is useful for understanding session migration tooling.

## Facts
- In the develop profile, project-list, project-stats, and project-detect each run python3 ~/.hermes/skills/productivity/projects/scripts/projects.py list, stats, or detect with type exec
- session-transfer runs python3 ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py with arguments $1 $2 $3
- session-merge runs python3 ~/.hermes/session_move.py merge and session-move runs python3 ~/.hermes/session_move.py move
- session_move.py is referenced in profiles/cc, develop, personal, and shop config.yaml, at lines around 605-629, so it is shared across profiles rather than develop-only

## Concepts
- Hermes profile config quick_commands
- YAML configuration
- session merge and move
- session transfer script

## Files
- `~/.hermes/profiles/develop/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/personal/config.yaml`
- `~/.hermes/profiles/shop/config.yaml`
- `~/.hermes/session_move.py`

_Importance: 2 · Confidence: 1_
