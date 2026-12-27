---
type: CommandRun
title: Check Hermes desktop process and connections.json state on mini.local
description: PID 55790 dead; a different desktop instance (PID 12229) is running
resource: agentmemory://observation/obs_mtd4felo_d3f77b60810e
tags: ["Hermes desktop app", "connections.json", "SSH connection management", "commandrun"]
timestamp: 2026-08-28T15:43:15.370833+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

A check for a previously tracked Hermes desktop PID found it no longer running, while a newer desktop instance (PID 12229) is active. The connections.json file shows three configured connections (local, pve, pro) with plaintext-stored SSH tokens and a primary/lastUsed state of "local".

## Facts
- PID 55790 is not running on mini.local
- Hermes desktop process (PID 12229) running from /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes, started 2026-08-28 10:42:44
- connections.json at ~/Library/Application Support/Hermes/connections.json, mtime 2026-08-28 10:43:04
- connections.json version 2, primary "local", launchMode "primary", lastUsed "local"
- Three connections defined: local ("This device"), pve (SSH to 10.1.2.1 as davec), pro (SSH to pro.local as davec)
- SSH connection tokens are stored in plain encoding (values redacted)

## Concepts
- Hermes desktop app
- connections.json
- SSH connection management

## Files
- `~/Library/Application Support/Hermes/connections.json`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`

_Importance: 4 · Confidence: 1_
