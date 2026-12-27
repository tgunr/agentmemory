---
type: CommandRun
title: Hermes desktop boot log: backend ready on 62817, two SSH dashboards spawned
description: Full current-launch log from 06:28 onward, backend process check
resource: agentmemory://observation/obs_muo0zu49_a1b73549e2fb
tags: ["SSH lifecycle management", "remote dashboard spawning", "port forwarding", "Hermes backend boot", "commandrun"]
timestamp: 2026-09-30T11:32:20.406947+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 3
confidence: 1
---
# Summary

Desktop app booted, spawned local Hermes backend on port 62817, and established SSH control masters to two remote hosts (Darwin and Linux). Remote dashboards were spawned and port-forwarded locally (62930, 62938). Both remotes run Hermes Agent v0.21.x with one carried commit.

## Facts
- Desktop launched 2026-09-30 06:28:39; merged login-shell PATH into process.env for backend spawn
- Attached attempt to http://127.0.0.1:62394 failed: no session token published; not attaching
- Backend resolved at /Users/davec/.hermes/hermes-agent; `serve` supported
- Local Hermes backend ready on 127.0.0.1:62817 (HERMES_BACKEND_READY / HERMES_DASHBOARD_READY)
- SSH control master opened to davec@10.1.2.1:22 (remote platform Darwin/arm64)
- SSH control master opened to davec@192.168.88.128:22 (remote platform Linux/x86_64)
- Remote hermes on Darwin: v0.21.3 (upstream 490e6b59, local e175cc40 +1 carried commit) at ~/.local/bin/hermes
- Remote hermes on Linux: v0.21.4 (upstream 07610317, local 758dfae1 +1 carried commit) at /home/davec/.local/share/../bin/hermes
- Remote dashboards spawned: Darwin pid 17230 bound port 49230; Linux pid 1756711 bound port 39679
- Port forwarding: 127.0.0.1:62930 -> 127.0.0.1:49230 (Darwin); 127.0.0.1:62938 -> 127.0.0.1:39679 (Linux)
- Backend process running as python3 (pid 7054, parent 6421) from python-3.14.7 darwin-arm64 toolchain

## Concepts
- SSH lifecycle management
- remote dashboard spawning
- port forwarding
- Hermes backend boot

## Files
- `/Users/davec/.hermes/logs/desktop.log`
- `/Users/davec/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
