---
type: CommandRun
title: Inspect Hermes state dir, locks, sockets, and desktop.log tail
description: Reconnaissance of Hermes runtime state files and recent desktop log activity
resource: agentmemory://observation/obs_mxly4gbk_3ca51961cabe
tags: ["Hermes state directory", "heartbeat files", "SSH control master", "port forwarding", "fleet roster / bot roster", "gateway routing (primary/secondary)", "Hermes backend timeout recovery", "commandrun"]
timestamp: 2026-12-13T14:35:31.616342+00:00
source: agentmemory
session_id: 20261213_083339_3e7163
importance: 4
confidence: 1
---
# Summary

Listed Hermes runtime state, lock, and log artifacts to understand daemon/socket health. No control socket exists, and the desktop log reveals an 8-second backend connect timeout at 12:56 on Dec 12 that self-recovered, after which SSH lifecycle to pve (Darwin/arm64) and pro (Linux/x86_64) hosts succeeded and remote dashboards were spawned/forwarded.

## Facts
- ~/.hermes/state/ contains dashboard_clients.heartbeat (0 bytes, Dec 13 08:35), gateway.heartbeat (180 bytes, Dec 13 08:31), gateway.lifecycle.json (201 bytes, Dec 13 08:31), and rich_sent_index.json (7320 bytes, Dec 12 12:51)
- ~/.hermes/locks/ contains only desktop-build-977a2b64e85cdb790c45a1a9.lock (0 bytes, Sep 30)
- No control socket files found in ~/.hermes/*.sock, ~/.hermes/state/*.sock, or ~/.hermes/run
- desktop.log shows a socket request timeout on 2026-12-12 12:56:23, followed by "[fleet-roster] local: Timed out connecting to Hermes backend after 8000ms" at 12:56:26, then "connection recovered" at 12:56:29
- After recovery, SSH control masters opened to davec@10.1.2.1 (Darwin/arm64) and davec@192.168.88.128 (Linux/x86_64); hermes found at /Users/davec/.local/bin/hermes and /home/davec/bin/hermes
- Remote hermes version reported as "Hermes Agent v1.0.2 (2026.9.24) · stable · local 750c82d8c6ea"
- Remote dashboard spawned pid=17395, bound port 55517, with SSH port forwarding 127.0.0.1:57032 -> 127... (truncated)
- bot-roster snapshot reports active=local, answered=345f4350, bots: local/default, local/ai, local/cc, local/designer, local/ollama, local/systems, local/worker, pve/default, pro/default
- gateway-route entries for conn:pve::default and conn:pro::default use via=secondary with primary=local/default

## Concepts
- Hermes state directory
- heartbeat files
- SSH control master
- port forwarding
- fleet roster / bot roster
- gateway routing (primary/secondary)
- Hermes backend timeout recovery

## Files
- `~/.hermes/state/dashboard_clients.heartbeat`
- `~/.hermes/state/gateway.heartbeat`
- `~/.hermes/state/gateway.lifecycle.json`
- `~/.hermes/state/rich_sent_index.json`
- `~/.hermes/locks/desktop-build-977a2b64e85cdb790c45a1a9.lock`
- `~/.hermes/logs/desktop.log`

_Importance: 4 · Confidence: 1_
