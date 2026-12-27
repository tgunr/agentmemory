---
type: CommandRun
title: Polled Hermes desktop startup and SSH lifecycle logs
description: Local backend became ready on port 62817; remote dashboards spawned successfully
resource: agentmemory://observation/obs_muo0wsnq_ca9003181947
tags: ["Hermes desktop startup", "backend lifecycle", "SSH remote dashboard", "session token", "commandrun"]
timestamp: 2026-09-30T11:29:58.547437+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

The terminal command waited for startup completion and then inspected the Hermes desktop log. It confirms a fresh local backend launch and readiness on port 62817, plus successful SSH-based remote platform detection, version checks, and dashboard spawning. The separate launch2 log contained no captured output at polling time.

## Facts
- /tmp/hermes-verify-launch2.log was empty when polled after the 75-second delay
- desktop.log shows the Hermes desktop app resolved and started the backend at /Users/davec/.hermes/hermes-agent
- Existing endpoint http://127.0.0.1:62394 did not publish a session token, so the app did not attach to it
- Local Hermes backend became ready on 127.0.0.1:62817 at 2026-09-30 06:28:47
- SSH lifecycle detected remote platforms Darwin/arm64 and Linux/x86_64
- Remote Hermes versions reported were v0.21.3 (upstream 490e6b59) and v0.21.4 (upstream 07610317)
- Remote dashboards were spawned and bound ports 49230 and 39679

## Concepts
- Hermes desktop startup
- backend lifecycle
- SSH remote dashboard
- session token

## Files
- `/tmp/hermes-verify-launch2.log`
- `~/.hermes/logs/desktop.log`
- `/tmp/d3.log`

_Importance: 5 · Confidence: 1_
