---
type: FileRead
title: Read tail of Hermes config.yaml
description: Lines 1120-1138 of /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mtbl0k2l_063ade8da711
tags: ["YAML configuration", "Hermes agent config", "fileread"]
timestamp: 2026-08-27T13:52:03.737425+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 2
confidence: 1
---
# Summary

The agent read the final lines of the Hermes YAML configuration file. The content reveals a list of available tools/skills and platform integrations, both currently disabled, providing insight into the agent's configured capabilities.

## Facts
- File path: /Users/davec/.hermes/config.yaml
- Read offset: 1120, limit: 90, total lines: 1138, file size: 26291 bytes
- Content lists tool names: memory, session_search, skills, spotify, stt, terminal, todo, tts, video, video_gen, vision, web, x_search, yuanbao
- Platform sections present: bluebubbles (enabled: false), telegram (enabled: false)
- Read was not truncated, file is not binary or image

## Concepts
- YAML configuration
- Hermes agent config

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
