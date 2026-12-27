---
type: file_edit
title: Increased llama.cpp context length in launch agent
description: Updated /Users/davec/Library/LaunchAgents/com.davec.llamacpp.plist to use 65536 as the -c value
resource: agentmemory://observation/obs_msalqv12_2f3f7ebe98f7
tags: ["launchd plist", "llama.cpp", "context length", "file_edit"]
timestamp: 2026-08-01T16:45:02.435127+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 6
confidence: 1
---
# Summary

A launchd agent configuration for llama.cpp was edited to increase its context size from 8192 to 65536. This is a focused configuration change that may affect memory usage and available context for loaded models.

## Facts
- Changed the -c argument value from 8192 to 65536 in the llama.cpp launch agent plist.
- The patch succeeded and the diff shows a single line change from 8192 to 65536.
- The surrounding configuration still includes -ngl 99.
- Lint was skipped because no linter supports .plist files.

## Concepts
- launchd plist
- llama.cpp
- context length

## Files
- `/Users/davec/Library/LaunchAgents/com.davec.llamacpp.plist`

_Importance: 6 · Confidence: 1_
