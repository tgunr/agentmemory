---
type: CommandRun
title: List local TCP listening ports on localhost
description: lsof query filtered to exclude redis and python3.1
resource: agentmemory://observation/obs_mt4h7ia9_95ed98e2094c
tags: ["localhost port enumeration", "lsof", "listening TCP sockets", "commandrun"]
timestamp: 2026-08-22T14:31:06.317369+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 4
confidence: 1
---
# Summary

A terminal command enumerated all TCP sockets in LISTEN state on 127.0.0.1, excluding redis and python3.1 processes. The output identified 17 active local listeners from applications including ollama, node, Python, GitKraken, Code Helper, llama, and several others, providing a snapshot of locally bound services and their ports.

## Facts
- Command: lsof -i -P -n 2>/dev/null | grep -E "127.0.0.1:[0-9]+.*LISTEN" | grep -v redis | grep -v "python3.1"
- 17 listening entries found across multiple processes
- ollama listening on 127.0.0.1:11434
- node listening on 127.0.0.1:3113 and 127.0.0.1:3025
- Python listening on 127.0.0.1:22222
- llama on 127.0.0.1:9931, llama-ser on 127.0.0.1:55461
- Code\\x20H on ports 3090, 50998, 50646
- GitKraken on ports 50320, 50324
- BetterTou on ports 8002, 64832
- Other listeners: iii (3111, 3112), Dropshare (34344), SetappAge (2432), Google (9222), stable (9277), kilo (4096)

## Concepts
- localhost port enumeration
- lsof
- listening TCP sockets

_Importance: 4 · Confidence: 1_
