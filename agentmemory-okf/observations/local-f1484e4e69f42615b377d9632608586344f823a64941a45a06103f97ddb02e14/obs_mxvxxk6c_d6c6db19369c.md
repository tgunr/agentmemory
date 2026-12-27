---
type: CommandRun
title: SSH inspect agentmemory-proxy.service on 10.1.2.1
description: Retrieved systemd unit for reverse proxy
resource: agentmemory://observation/obs_mxvxxk6c_d6c6db19369c
tags: ["systemd service", "reverse proxy", "agentmemory", "Kilo", "Ollama", "commandrun"]
timestamp: 2026-12-20T14:27:51.779068+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

Inspected the agentmemory-proxy systemd unit over SSH. The proxy fronts agentmemory, routing chat to Kilo and embeddings to Ollama, running node on port 8081. The echo separator failed under zsh, so the later is-active/status checks did not return output.

## Facts
- SSH target 10.1.2.1
- agentmemory-proxy.service is a reverse proxy: chat→Kilo, embeddings→Ollama
- ExecStart: /usr/bin/node /usr/local/bin/agentmemory-proxy.js
- PROXY_PORT=8081, Type=simple, Restart=always, RestartSec=5
- Service file located at /etc/systemd/system/agentmemory-proxy.service
- Remote shell is zsh; "echo ===" triggered "zsh:1: == not found", truncating subsequent status checks

## Concepts
- systemd service
- reverse proxy
- agentmemory
- Kilo
- Ollama

## Files
- `/etc/systemd/system/agentmemory-proxy.service`
- `/usr/local/bin/agentmemory-proxy.js`

_Importance: 4 · Confidence: 1_
