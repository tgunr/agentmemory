---
type: file_edit
title: Patched shell-command-patterns skill with ssh and backgrounding warnings
description: skill_manage applied 3 patch operations successfully
resource: agentmemory://observation/obs_mxg6j2qj_272af449c9f3
tags: ["shell-command-patterns", "pkill -f pattern matching", "ssh quoting", "terminal tool backgrounding", "file_edit"]
timestamp: 2026-12-09T13:44:13.723586+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

A skill_manage call applied three documentation patches to the shell-command-patterns skill. The patches add operational safety warnings about pkill -f matching through ssh, nested quote breaking over ssh, and the terminal tool rejecting backgrounded foreground commands. All operations applied successfully with no errors.

## Facts
- Three patch operations applied to skill "shell-command-patterns", all succeeded
- Added warning: pkill -f via ssh matches remote shell argv and can kill your own session (returns 255 with empty output); use pgrep -af then kill, or script file
- Added warning: nested quotes through ssh '...' break on inner single quotes (awk, grep); use double-quoted outer layer or send script via stdin/scp
- Added warning: terminal tool rejects FOREGROUND commands using & backgrounding; use script file or background=true
- Tool call duration 656ms, status ok, no error

## Concepts
- shell-command-patterns
- pkill -f pattern matching
- ssh quoting
- terminal tool backgrounding

## Files
- `shell-command-patterns`

_Importance: 5 · Confidence: 1_
