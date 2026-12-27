---
type: CommandRun
title: Hermes dashboard active but agent reports stopped on pve.local
description: SSH to pve.local started hermes-dashboard.service and checked agent status
resource: agentmemory://observation/obs_mtkawjej_fcc48947957c
tags: ["systemd user services", "SSH remote execution", "Hermes agent", "llamacpp provider", "GGUF model", "commandrun"]
timestamp: 2026-09-02T16:18:55.672711+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

Connected to pve.local via SSH, started the hermes-dashboard user systemd service, waited 15 seconds, and confirmed it is active. The Hermes agent status check then reported the agent as stopped despite the dashboard service running, using a Qwen2.5 7B GGUF model with the custom llamacpp provider. This indicates the dashboard frontend may be up while the underlying agent backend is not operational.

## Facts
- SSH to pve.local ran systemctl --user start hermes-dashboard.service
- hermes-dashboard.service is active after 15 second wait
- Hermes agent model: /home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf (GGUF)
- Hermes agent provider: custom:llamacpp
- Hermes agent status: ✗ stopped
- Command exit code 0, no error

## Concepts
- systemd user services
- SSH remote execution
- Hermes agent
- llamacpp provider
- GGUF model

## Files
- `~/.hermes/hermes-agent/venv/bin/hermes`
- `/home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf`

_Importance: 5 · Confidence: 1_
