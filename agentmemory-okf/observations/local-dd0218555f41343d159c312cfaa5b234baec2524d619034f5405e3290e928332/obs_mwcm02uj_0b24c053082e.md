---
type: CommandRun
title: Search BTT logs for AI configuration details
description: Analyzing BetterTouchTool logs for Kilo/AI model configurations
resource: agentmemory://observation/obs_mwcm02uj_0b24c053082e
tags: ["AI Remote Config", "openai-completion", "BetterTouchTool", "kilo-auto/efficient", "kilo-auto/free", "commandrun"]
timestamp: 2026-11-11T21:06:34.216912+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 4
confidence: 1
---
# Summary

The user searched through BetterTouchTool logs to identify the specific AI models and API types currently in use. The logs reveal that both a config assistant and a general Kilo configuration are active using OpenAI-compatible completion endpoints.

## Facts
- Found multiple AI Remote configurations using 'openai-completion' apiType
- Identified 'BetterTouchTool AI Config Assistant' using model 'kilo-auto/efficient'
- Identified 'Kilo' configuration using model 'kilo-auto/free'
- Config IDs: 6F64EF11-A292-4500-A260-6EA1690231E1 (Assistant) and Kilo (General)

## Concepts
- AI Remote Config
- openai-completion
- BetterTouchTool
- kilo-auto/efficient
- kilo-auto/free

## Files
- `~/Library/Application Support/BetterTouchTool/Logs/com.hegenberg.bettertouchtool-setapp 2026-11-10--16-28-11-815.log`

_Importance: 4 · Confidence: 1_
