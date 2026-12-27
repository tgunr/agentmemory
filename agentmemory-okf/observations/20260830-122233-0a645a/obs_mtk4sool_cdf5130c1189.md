---
type: CommandRun
title: Patched llama proxy port and restarted service
description: SSH to pve.local, changed PROXY_PORT from 9090 to 9091 in /tmp/llama_proxy.py
resource: agentmemory://observation/obs_mtk4sool_cdf5130c1189
tags: ["reverse proxy", "llama.cpp server", "FastAPI", "systemd/nohup service restart", "port configuration", "commandrun"]
timestamp: 2026-09-02T13:27:58.194299+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 6
confidence: 1
---
# Summary

The agent SSH'd into pve.local, inspected /tmp/llama_proxy.py which had PROXY_PORT set to 9090, rewrote the file with PROXY_PORT = 9091, killed the old proxy process, restarted it using the project virtualenv, and verified the new instance is listening on port 9091 with logs written to /tmp/llama_proxy.log.

## Facts
- SSH target: pve.local
- File modified: /tmp/llama_proxy.py
- Original PROXY_PORT: 9090
- New PROXY_PORT: 9091
- LLAMA_BASE: http://127.0.0.1:8080
- Proxy restarted via nohup with venv at ~/.hermes/hermes-agent/venv/bin/activate
- Verification confirmed proxy is listening on port 9091
- Command required user approval due to pkill self-termination risk

## Concepts
- reverse proxy
- llama.cpp server
- FastAPI
- systemd/nohup service restart
- port configuration

## Files
- `/tmp/llama_proxy.py`
- `/tmp/llama_proxy.log`

_Importance: 6 · Confidence: 1_
