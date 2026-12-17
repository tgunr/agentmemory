---
type: discovery
title: List macOS Launch Daemons and Agents
description: Inspecting system and user-level persistence mechanisms
resource: agentmemory://observation/obs_mufmz9s3_849464d16e6d
tags: ["macOS Launchd", "LaunchDaemons", "LaunchAgents", "Persistence mechanisms", "discovery"]
timestamp: 2026-09-24T14:37:50.017728+00:00
source: agentmemory
session_id: 20260924_093549_969c82
importance: 3
confidence: 1
---
# Summary

The user executed a command to list background services (LaunchDaemons and LaunchAgents) across the system and user directories. This reveals the current environment's background processes, including development tools like Docker/Podman and custom AI-related services (ai.hermes).

## Facts
- /Library/LaunchAgents/ contains Google Keystone and XQuartz services.
- /Library/LaunchDaemons/ contains Docker, Podman, Wireshark, and Proxyman services.
- ~/Library/LaunchAgents/ contains several 'ai.hermes' related services (gateway, webui, watchdog, etc.).
- Podman helper is present: com.github.containers.podman.helper-davec.plist

## Concepts
- macOS Launchd
- LaunchDaemons
- LaunchAgents
- Persistence mechanisms

## Files
- `/Library/LaunchAgents/`
- `/Library/LaunchDaemons/`
- `~/Library/LaunchAgents/`

_Importance: 3 · Confidence: 1_
