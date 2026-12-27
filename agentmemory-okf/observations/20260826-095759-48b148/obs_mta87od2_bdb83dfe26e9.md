---
type: CommandRun
title: Ollama service investigation on macOS
description: Terminal command checking launchd, processes, and listening ports
resource: agentmemory://observation/obs_mta87od2_bdb83dfe26e9
tags: ["launchd plist agents", "Ollama daemon", "process tree inspection", "port listening check", "commandrun"]
timestamp: 2026-08-26T15:05:54.706932+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 5
confidence: 1
---
# Summary

Investigated Ollama deployment on macOS by checking launchd agents, process tree, GUI status, and listening ports. Found ollama running as a daemon on port 11434 (not via Ollama.app GUI), with three launchd plist configurations present. A python process also listens on port 8000. llama-server PID 25936 could not be traced to a parent.

## Facts
- Three launchd plist files mention ollama: ai.hermes.gateway-ollama.plist, com.davec.ollama-lan.plist.disabled, net.polymicro.ollama.plist
- llama-server PID 25936 has no identifiable parent process
- Ollama.app GUI (Contents/MacOS/Ollama) is not running
- ollama process PID 1345 listens on TCP *:11434
- python3.1 process PID 74253 listens on TCP 127.0.0.1:8000
- Nothing listens on port 63025

## Concepts
- launchd plist agents
- Ollama daemon
- process tree inspection
- port listening check

## Files
- `/Library/LaunchAgents/ai.hermes.gateway-ollama.plist`
- `/Library/LaunchAgents/com.davec.ollama-lan.plist.disabled`
- `/Library/LaunchAgents/net.polymicro.ollama.plist`

_Importance: 5 · Confidence: 1_
