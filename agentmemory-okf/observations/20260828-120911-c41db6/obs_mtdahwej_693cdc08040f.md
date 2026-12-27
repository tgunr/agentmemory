---
type: CommandRun
title: Inspect desktop-ssh sockets and SSH DNS usage
description: Terminal investigation of ~/.hermes/desktop-ssh and Electron app code
resource: agentmemory://observation/obs_mtdahwej_693cdc08040f
tags: ["SSH control sockets", "Electron main process", "DNS resolution", "Hermes desktop app", "commandrun"]
timestamp: 2026-08-28T18:33:09.448592+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

The command investigated the desktop-ssh control socket directory to understand SSH connection management in the Hermes desktop app. It found active control sockets including test_pro.sock and confirmed the system SSH binary is at /usr/bin/ssh. A search for custom DNS resolution code in the Electron main process found no matches, suggesting the app relies on system DNS resolution.

## Facts
- ~/.hermes/desktop-ssh/ contains two hash-named directories (58ed48c00315698b4310a4bd3fb25ad6, d0d637ab0175fbd5692b6f3069575319) and a test_pro.sock socket
- test_pro.sock was created Aug 28 13:32
- SSH binary is located at /usr/bin/ssh
- grep for dns.lookup, dns.resolve, net.isIP, family in electron/ssh-connection.ts and electron/main.ts returned no matches

## Concepts
- SSH control sockets
- Electron main process
- DNS resolution
- Hermes desktop app

## Files
- `~/.hermes/desktop-ssh/test_pro.sock`
- `~/.hermes/desktop-ssh/58ed48c00315698b4310a4bd3fb25ad6`
- `~/.hermes/desktop-ssh/d0d637ab0175fbd5692b6f3069575319`
- `/usr/bin/ssh`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/ssh-connection.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/main.ts`

_Importance: 4 · Confidence: 1_
