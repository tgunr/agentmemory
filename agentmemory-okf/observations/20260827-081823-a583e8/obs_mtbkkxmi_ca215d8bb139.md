---
type: FileRead
title: Read Hermes config.yaml lines 1095-1114
description: Partial read of /Users/davec/.hermes/config.yaml (truncated, 1146 total lines)
resource: agentmemory://observation/obs_mtbkkxmi_ca215d8bb139
tags: ["YAML configuration", "Hermes config", "provider management", "session reset", "image generation gateway", "fileread"]
timestamp: 2026-08-27T13:39:54.807870+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 3
confidence: 1
---
# Summary

Read a truncated portion of the Hermes YAML configuration file, revealing enabled integrations, session reset behavior, and image generation settings. The read was cut off at line 1114, with known_builtin_toolsets just starting, requiring a follow-up read at offset 1115 to see the remainder.

## Facts
- File path: /Users/davec/.hermes/config.yaml
- Total lines: 1146, file size: 26354 bytes
- Read range: lines 1095-1114, truncated; continue at offset=1115
- Disabled/not listed items include teams_pipeline, xai, xai-provider, xiaomi-provider, zai-provider
- Enabled items: agentmemory_observer, browser/browser_use, custom-provider, dashboard_auth/nous, disk-cleanup, image_gen/fal, kilocode-provider
- session_reset config: at_hour: 4, idle_minutes: 1440, mode: none
- image_gen config: use_gateway: true
- known_builtin_toolsets section begins at line 1115

## Concepts
- YAML configuration
- Hermes config
- provider management
- session reset
- image generation gateway

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
