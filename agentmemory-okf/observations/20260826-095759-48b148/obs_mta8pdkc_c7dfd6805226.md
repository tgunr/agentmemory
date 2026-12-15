---
type: CommandRun
title: Inspect Ollama launchd services
description: Checking service status for net.polymicro.ollama and com.ollama.ollama
resource: agentmemory://observation/obs_mta8pdkc_c7dfd6805226
tags: ["launchd", "macOS service management", "XPC Service", "Electron app background process", "commandrun"]
timestamp: 2026-08-26T15:19:40.512877+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 4
confidence: 1
---
# Summary

The user attempted to diagnose Ollama's service status using launchctl. One service was missing, while the other is registered but currently inactive, suggesting the application is installed but not running as a background service.

## Facts
- net.polymicro.ollama service not found in gui/501 domain
- com.ollama.ollama is a submitted service managed by com.apple.xpc.ServiceManagement
- com.ollama.ollama state is currently "not running"
- Parent bundle identifier is com.electron.ollama (version 0.32.14)
- The service uses Squirrel.framework for background processes

## Concepts
- launchd
- macOS service management
- XPC Service
- Electron app background process

_Importance: 4 · Confidence: 1_
