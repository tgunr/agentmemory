---
type: CommandRun
title: Inspect mirror-okf-remote.sh variables via SSH
description: SSH to pve.local grepped OUT/PARENT/SUB definitions
resource: agentmemory://observation/obs_mutk1ai9_fdeb52eede79
tags: ["SSH remote execution", "shell script variable inspection", "git superproject working tree", "Bash scripting", "commandrun"]
timestamp: 2026-10-04T08:24:11.886805+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20261004_030009
importance: 5
confidence: 1
---
# Summary

An SSH command ran against pve.local to grep for OUT, PARENT, and SUB variable assignments in the mirror-okf-remote.sh script. The output shows OUT defined on line 18 pointing to /beta/ai/agentmemory/agentmemory-okf, and PARENT on line 49 using git rev-parse to detect the superproject working tree. No SUB variable was present, which helps clarify the script's configuration and parent-repo detection logic.

## Facts
- Host: pve.local, target file: /beta/ai/agentmemory-hooks/mirror-okf-remote.sh
- Line 18: OUT="/beta/ai/agentmemory/agentmemory-okf"
- Line 49: PARENT="$(git rev-parse --show-superproject-working-tree 2>/dev/null)"
- No SUB= variable definition was found
- Exit code: 0

## Concepts
- SSH remote execution
- shell script variable inspection
- git superproject working tree
- Bash scripting

## Files
- `/beta/ai/agentmemory-hooks/mirror-okf-remote.sh`

_Importance: 5 · Confidence: 1_
