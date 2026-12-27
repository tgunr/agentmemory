---
type: CommandRun
title: Investigated SSH invocation patterns in Hermes desktop app
description: Checked electron/ for SSH binary references, bundled SSH, and spawn calls
resource: agentmemory://observation/obs_mtdaszib_1e34274e676a
tags: ["SSH connection mode", "child_process spawn", "electron main process", "commandrun"]
timestamp: 2026-08-28T18:41:46.688738+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Searched the Hermes desktop app to determine how SSH connections are established. The app treats 'ssh' as a connection mode string in electron/main.ts but does not reference a specific SSH binary path or bundle its own SSH. The spawn call in ssh-connection.ts was not captured in the output, leaving the exact invocation mechanism unclear.

## Facts
- electron/main.ts references 'ssh' as a mode string at lines 8877, 8998, 9325, 9332, 9429, 9442, 9469, 9476, 9482, 9507
- No hardcoded SSH binary paths (/usr/bin/ssh, /bin/ssh, sshPath, which ssh) found in electron/
- No bundled SSH binary found in /Applications/Hermes.app
- grep for spawn( in electron/ssh-connection.ts returned no visible matches

## Concepts
- SSH connection mode
- child_process spawn
- electron main process

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/main.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/ssh-connection.ts`
- `/Applications/Hermes.app`

_Importance: 5 · Confidence: 1_
