---
type: CommandRun
title: SSH to pro.local: Hermes.app absent, hermes-agent running
description: Remote inspection of pro.local via terminal SSH hook
resource: agentmemory://observation/obs_mtd7widb_0ba759b9f02b
tags: ["SSH remote inspection", "hermes-agent", "connections.json", "safeStorage token encoding", "commandrun"]
timestamp: 2026-08-28T17:20:32.251940+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Ran an SSH command to pro.local to check whether Hermes.app is installed and running. The app bundle is missing from /Applications, but the hermes-agent Python service is actively running (dashboard and serve modes). connections.json confirms configured SSH connections to mini.local and pve.local alongside the local device, with tokens stored in safeStorage encoding. No Electron-based Hermes process was found.

## Facts
- SSH to pro.local succeeded as user davec; hostname is pro.local
- /Applications/Hermes.app/Contents/Resources/app.asar does not exist on pro.local
- Two hermes-agent python processes are running: hermes dashboard --no-open and hermes serve --isolated --host 127.0.0.1 --port 0
- connections.json exists at ~/Library/Application Support/Hermes/connections.json with version 2, primary local, launchMode last-used
- connections.json lists connections: local (local), mini (ssh to mini.local), pve (ssh to pve.local); tokens use safeStorage encoding
- VS Code Electron crashpad_handler processes are present but unrelated to Hermes

## Concepts
- SSH remote inspection
- hermes-agent
- connections.json
- safeStorage token encoding

## Files
- `/Users/davec/Library/Application Support/Hermes/connections.json`
- `/Users/davec/.hermes/hermes-agent/hermes`

_Importance: 5 · Confidence: 1_
