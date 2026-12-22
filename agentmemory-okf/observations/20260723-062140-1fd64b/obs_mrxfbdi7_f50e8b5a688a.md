---
type: CommandRun
title: Found Token Savings references in viewer index.html
description: grep search for token savings patterns in /Volumes/AI/agentmemory/src/viewer/
resource: agentmemory://observation/obs_mrxfbdi7_f50e8b5a688a
tags: ["grep", "token savings", "viewer UI stat card", "commandrun"]
timestamp: 2026-07-23T11:24:01.948082+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 3
confidence: 1
---
# Summary

A recursive grep searched the viewer directory for token savings related patterns and found one occurrence in index.html line 1456. The code generates an HTML stat-card displaying token savings percentage, absolute token count, and cost saved. This confirms where token savings metrics are surfaced in the viewer UI.

## Facts
- Command: grep -rn "token.savings|tokenSavings|Token Savings|token_savings" /Volumes/AI/agentmemory/src/viewer/ 2>/dev/null | head -20
- Single match found in /Volumes/AI/agentmemory/src/viewer/index.html at line 1456
- Match renders a stat-card with label "Token Savings", showing savings percentage and tokens saved via toLocaleString()
- Exit code 0, no errors

## Concepts
- grep
- token savings
- viewer UI stat card

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 3 · Confidence: 1_
