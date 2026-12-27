---
type: CommandRun
title: SSH diagnostic of Hermes agent status on pve.local
description: Ran remote checks for hermes-dashboard service, hermes serve processes, and direct LLM API curl test
resource: agentmemory://observation/obs_mtkbcpk3_a998942eb14c
tags: ["Hermes agent hermes serve isolated mode", "SSH session token authentication", "LLM inference API endpoint", "GGUF model file", "systemd user service", "commandrun"]
timestamp: 2026-09-02T16:31:30.144563+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

An SSH command was run against pve.local to verify the Hermes agent's health. It confirmed two isolated hermes serve processes are active, each bound to 127.0.0.1 on an ephemeral port with SSH session token authentication. However, a direct curl to the Hermes API on port 9119 produced no output, suggesting the dashboard/API endpoint may not be reachable or responding on that port despite the serve processes running.

## Facts
- Executed over SSH to pve.local with a 130s timeout; exit code 0
- Two hermes serve processes running in isolated mode on 127.0.0.1 with dynamic port (port 0): PIDs 2792360 and 2792942
- Each hermes serve instance uses an SSH session token file under /home/davec/.hermes/desktop-ssh/ and a unique --ssh-owner-nonce
- Direct API test to http://127.0.0.1:9119/v1/chat/completions returned no visible response body
- Model targeted in API test: /home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf
- systemctl --user status hermes-dashboard.service output was interleaved with MCP server process listings (redmine, sequential-thinking, brave-search, context7, desktop-commander)

## Concepts
- Hermes agent hermes serve isolated mode
- SSH session token authentication
- LLM inference API endpoint
- GGUF model file
- systemd user service

## Files
- `/home/davec/.hermes/hermes-agent/hermes`
- `/home/davec/.hermes/desktop-ssh/af691c5088302e98d274d0b3ea4f8590/0d12da76290aec8f.token`
- `/home/davec/.hermes/desktop-ssh/4c9b71d61ebf614375850a511d14bbf3/6fa3e930806e780f.token`
- `/home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf`

_Importance: 4 · Confidence: 1_
