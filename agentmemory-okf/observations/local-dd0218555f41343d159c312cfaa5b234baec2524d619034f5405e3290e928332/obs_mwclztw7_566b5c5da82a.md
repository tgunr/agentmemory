---
type: CommandRun
title: Inspect BetterTouchTool Logs for Kilo/Auth Errors
description: Searching logs for 'kilo', '401', or 'unauthorized' in BTT logs
resource: agentmemory://observation/obs_mwclztw7_566b5c5da82a
tags: ["log analysis", "openai-completion", "BetterTouchTool", "Kilo AI", "commandrun"]
timestamp: 2026-11-11T21:06:22.612129+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 4
confidence: 1
---
# Summary

The user searched BetterTouchTool logs for potential authentication errors or Kilo-related activity. The grep results show successful configuration logs for Kilo models but do not explicitly surface 401 or unauthorized errors in the provided tail.

## Facts
- Logs indicate usage of 'kilo-auto/free' and 'kilo-auto/efficient' models via openai-completion API type.
- BetterTouchTool AI Config Assistant uses model 'kilo-auto/efficient'.
- Kilo general config uses model 'kilo-auto/free'.
- Logs show frequent AI Remote configuration entries for ai.kilo.desktop.

## Concepts
- log analysis
- openai-completion
- BetterTouchTool
- Kilo AI

## Files
- `~/Library/Application Support/BetterTouchTool/Logs/com.hegenberg.bettertouchtool-setapp 2026-11-10--16-28-11-815.log`

_Importance: 4 · Confidence: 1_
