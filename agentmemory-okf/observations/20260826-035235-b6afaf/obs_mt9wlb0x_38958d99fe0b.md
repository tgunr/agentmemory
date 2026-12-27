---
type: FileRead
title: Read config.yaml provider and session_reset section
description: /Users/davec/.hermes/config.yaml lines 1060-1089 of 1147
resource: agentmemory://observation/obs_mt9wlb0x_38958d99fe0b
tags: ["Hermes config", "YAML configuration", "provider list", "session reset", "fileread"]
timestamp: 2026-08-26T09:40:35.212148+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

Read a segment of the Hermes YAML config showing the tail of a disabled/enabled provider list and the start of the session_reset block. The file is larger than the read window, with more configuration remaining after line 1089.

## Facts
- Read lines 1060-1089 of /Users/davec/.hermes/config.yaml (total 1147 lines, 27816 bytes)
- Content includes provider entries (openai, openai-codex, openrouter-provider, qwen-oauth-provider, xai-provider, zai-provider, etc.)
- Enabled list includes agentmemory_observer, browser/browser_use, custom-provider, dashboard_auth/nous, disk-cleanup, image_gen/fal, kilocode-provider
- session_reset section: at_hour: 4, idle_minutes: 1440, mode: none
- File read was truncated; hint indicates continuing at offset=1090

## Concepts
- Hermes config
- YAML configuration
- provider list
- session reset

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
