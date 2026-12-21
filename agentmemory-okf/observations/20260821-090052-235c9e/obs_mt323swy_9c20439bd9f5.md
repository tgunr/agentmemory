---
type: CommandRun
title: List source project directories under /Volumes/AI/src
description: Directory listing of AI source repository root
resource: agentmemory://observation/obs_mt323swy_9c20439bd9f5
tags: ["directory listing", "local repository layout", "commandrun"]
timestamp: 2026-08-21T14:40:33.053216+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 2
confidence: 1
---
# Summary

Listed the top-level directories containing AI-related source projects under /Volumes/AI/src. The listing reveals the local repo checkout layout (LLM proxies like litellm, inference engines llama.cpp/whisper.cpp, agent frameworks, and openwarp projects), useful for locating code in subsequent work.

## Facts
- Command: cd /Volumes/AI/src && ls -d */ | head -30
- Exit code 0, no errors
- Directories found: agenticseek/, ai-dial/, exo/, litellm/, llama.cpp/, MCP-router-fm/, odysseus/, open-interpreter/, openwarp.1/, openwarp/, whisper.cpp/
- 11 directories total returned (fewer than the 30-line limit)

## Concepts
- directory listing
- local repository layout

## Files
- `/Volumes/AI/src`
- `/Volumes/AI/src/litellm`
- `/Volumes/AI/src/llama.cpp`
- `/Volumes/AI/src/whisper.cpp`
- `/Volumes/AI/src/open-interpreter`
- `/Volumes/AI/src/openwarp`

_Importance: 2 · Confidence: 1_
