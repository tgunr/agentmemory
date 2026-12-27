---
type: CommandRun
title: SSH wrapper setup and Hermes desktop process termination
description: Terminal command execution with process kill
resource: agentmemory://observation/obs_mtdavaqa_9b2bf0fb8249
tags: ["SSH wrapper", "process management", "PATH manipulation", "Hermes desktop", "pgrep kill", "commandrun"]
timestamp: 2026-08-28T18:43:34.543066+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Set up an SSH wrapper by chmodding /tmp/ssh-wrap.sh executable and symlinking it as /tmp/sshbin/ssh, then attempted to kill all Hermes desktop processes matching "apps/desktop/release" via a pgrep-based kill loop. The command required explicit user approval due to self-termination risk from pgrep expansion and exited with code 255; Hermes must be relaunched with PATH=/tmp/sshbin prioritized.

## Facts
- Created executable symlink /tmp/sshbin/ssh -> /tmp/ssh-wrap.sh
- Kill loop targeted processes matching pgrep -fl "apps/desktop/release"
- Command exited with code 255
- User approval required for kill process via pgrep/pidof expansion due to self-termination risk
- Next step: relaunch Hermes with PATH=/tmp/sshbin first

## Concepts
- SSH wrapper
- process management
- PATH manipulation
- Hermes desktop
- pgrep kill

## Files
- `/tmp/ssh-wrap.sh`
- `/tmp/sshbin/ssh`

_Importance: 5 · Confidence: 1_
