---
type: CommandRun
title: Sudo command blocked by desktop commander
description: Attempted privilege check via sudo -n true
resource: agentmemory://observation/obs_mt7ho0g0_b8d69b3e4200
tags: ["command execution restriction", "sudo privilege check", "desktop commander", "commandrun"]
timestamp: 2026-08-24T17:07:14.876525+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 5
confidence: 1
---
# Summary

A sudo privilege verification command was rejected by the desktop commander process manager. The command attempted to test passwordless sudo access using `sudo -n true` but was blocked before execution, indicating command filtering or allowlist enforcement.

## Facts
- Tool: mcp__desktop_commander__start_process
- Command: sudo -n true 2&>1 && echo SUDO_OK || echo SUDO_FAIL
- Timeout: 30000ms
- Result: Error - Command not allowed

## Concepts
- command execution restriction
- sudo privilege check
- desktop commander

_Importance: 5 · Confidence: 1_
