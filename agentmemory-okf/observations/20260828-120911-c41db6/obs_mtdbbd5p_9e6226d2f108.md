---
type: file_write
title: Gateway SSH connection debugging note written
description: skill_manage wrote references/gateway-ssh-connection-debug.md to hermes-desktop skill
resource: agentmemory://observation/obs_mtdbbd5p_9e6226d2f108
tags: ["SSH connection debugging", "hermes-desktop gateway connection", "hostname resolution trap", "No route to host", "SSH control sockets ~/.hermes/desktop-ssh/*.sock", "file_write"]
timestamp: 2026-08-28T18:56:04.185351+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A reference debugging file was written documenting SSH connection failures (No route to host) between the Hermes desktop and remote gateway. It covers the architecture (system ssh spawn, control sockets), a decisive diagnostic sequence (ping, ssh test, DNS lookup, ps/ssh -O check), and traps to avoid (PATH wrappers, broad pkill). The note explains that interactive ssh working while the app fails indicates a hostname-resolution trap, and that stale error banners require a full app restart.

## Facts
- File written: references/gateway-ssh-connection-debug.md
- Full path: /Users/davec/.hermes/skills/software-development/hermes-desktop/references/gateway-ssh-connection-debug.md
- Skill: hermes-desktop
- Desktop spawns system /usr/bin/ssh via spawnFn in electron/ssh-connection.ts; no ssh2 library involved
- Control sockets live in ~/.hermes/desktop-ssh/*.sock; diagnostic via ps and ssh -O check
- Hostname resolution trap: macOS/mDNS can return unreachable fe80/ULA addresses causing No route to host
- Fix: set connection host in ~/Library/Application Support/Hermes/connections.json to literal IPv4
- Stale error banner persists in running instance until full Quit (Cmd+Q) + relaunch; reopening asar bundle does not restart running app
- PATH-wrapper interception does not work; do not pkill -f "MacOS/Hermes" (kills agent tunnel)

## Concepts
- SSH connection debugging
- hermes-desktop gateway connection
- hostname resolution trap
- No route to host
- SSH control sockets ~/.hermes/desktop-ssh/*.sock

## Files
- `/Users/davec/.hermes/skills/software-development/hermes-desktop/references/gateway-ssh-connection-debug.md`

_Importance: 5 · Confidence: 1_
