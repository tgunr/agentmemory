---
type: Search
title: Found Token Savings display in viewer index.html
description: grep search for token metrics across agentmemory src
resource: agentmemory://observation/obs_mrxfbcnz_b4046fc63333
tags: ["token savings metrics display", "viewer UI stat card", "search"]
timestamp: 2026-07-23T11:24:00.860534+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 3
confidence: 1
---
# Summary

A grep search for function metrics and token savings patterns located a single occurrence in the viewer's index.html. The code renders a UI stat card displaying token savings percentage, absolute token count, and cost saved, indicating where savings metrics are surfaced to the user.

## Facts
- Match found in /Volumes/AI/agentmemory/src/viewer/index.html at line 1456
- Renders a stat-card div with label "Token Savings", percentage value, and subtitle showing tokens saved and cost saved
- Uses variables savings, tokensSaved (with toLocaleString), and costStr

## Concepts
- token savings metrics display
- viewer UI stat card

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 3 · Confidence: 1_
