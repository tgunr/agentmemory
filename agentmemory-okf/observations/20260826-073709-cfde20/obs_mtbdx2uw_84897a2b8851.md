---
type: discovery
title: Skill Discovery: macos-process-control
description: Capabilities for managing macOS processes and daemons via Hermes
resource: agentmemory://observation/obs_mtbdx2uw_84897a2b8851
tags: ["macOS process management", "AppleScript (osascript)", "bash 3.2 compatibility", "memory management (vm_stat)", "launchd/launchctl", "discovery"]
timestamp: 2026-08-27T10:33:24.149553+00:00
source: agentmemory
session_id: 20260826_073709_cfde20
importance: 5
confidence: 1
---
# Summary

The user viewed the 'macos-process-control' skill, which provides recipes for managing macOS system resources. It includes specific shell scripting patterns for memory measurement, GUI app control via AppleScript, and daemon management for reclaiming RAM.

## Facts
- macOS default bash is 3.2; avoid mapfile, use while/read loops instead
- vm_stat values contain trailing dots that must be stripped before arithmetic
- osascript is preferred for GUI apps to allow graceful state saving
- Ollama memory can be reclaimed by killing both ollama serve and llama-server processes
- Use awk -v to pass shell variables into BEGIN blocks

## Concepts
- macOS process management
- AppleScript (osascript)
- bash 3.2 compatibility
- memory management (vm_stat)
- launchd/launchctl

_Importance: 5 · Confidence: 1_
