---
type: CommandRun
title: Grep Hermes desktop logs for boot and lifecycle events
description: Ran terminal grep on ~/.hermes/logs/desktop.log to inspect startup and connection errors
resource: agentmemory://observation/obs_mxm9ki21_5ba8fd35515a
tags: ["Hermes desktop logs", "gateway boot failure", "fleet-roster", "ssh-lifecycle", "hermes:api", "commandrun"]
timestamp: 2026-12-13T19:55:56.137557+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A terminal command searched the Hermes desktop log for boot, API, fleet-roster, and ssh-lifecycle entries. The output reveals repeated backend connection timeouts, a "Hermes Desktop is quitting" event on Dec 12, and a gateway startup deadline failure on Dec 13, indicating the Hermes desktop gateway is failing to initialize properly.

## Facts
- Command: grep -nE "\[boot\]|update-gate|An update is finishing|\[hermes:api|\[fleet-roster\]|\[ssh-lifecycle\]" ~/.hermes/logs/desktop.log | sed -n '1,80p'
- Tool status: ok, duration 97ms, no error
- Logs show "Hermes Desktop is quitting" errors on 2026-12-12 around 12:49
- Multiple "Timed out connecting to Hermes backend" errors on 2026-12-12 around 12:56
- Desktop boot failed on 2026-12-13 11:04:49 with "Gateway starting (deadline)"
- Hermes Agent versions seen: v1.0.2 and v0.23.6
- Remote platforms detected: Darwin/arm64 and Linux/x86_64

## Concepts
- Hermes desktop logs
- gateway boot failure
- fleet-roster
- ssh-lifecycle
- hermes:api

## Files
- `~/.hermes/logs/desktop.log`

_Importance: 5 · Confidence: 1_
