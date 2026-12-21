---
type: Observation
title: Patched hermes-browser-use-key skill checklist
description: skill_manage tool patch operation
resource: agentmemory://observation/obs_mudtzgm9_92d8680b775c
tags: ["skill management", "browser use key validation", "provider resolution", "observation"]
timestamp: 2026-09-23T08:18:23.838971+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 3
confidence: 1
---
# Summary

The skill_manage tool patched the hermes-browser-use-key skill to expand its validation checklist, adding checks for gateway mode, API key header validation, and provider resolution status while retaining the original Hermes restart and key-missing checks.

## Facts
- Tool: skill_manage, action: patch, name: hermes-browser-use-key
- Added check: browser.use_gateway must be false (true forces managed mode, ignores key)
- Added check: key validates via X-Browser-Use-API-Key header → HTTP 200
- Added check: Provider resolves direct: available True managed False
- Retained original checks: Hermes restart after .env change; browser tool call no longer reports key missing
- Output: success true, 1 operation applied, file_path null

## Concepts
- skill management
- browser use key validation
- provider resolution

_Importance: 3 · Confidence: 1_
