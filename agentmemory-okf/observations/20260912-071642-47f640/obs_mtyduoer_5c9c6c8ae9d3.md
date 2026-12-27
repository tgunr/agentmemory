---
type: Search
title: Strings extraction from KiloUsageBar binary
description: Searched KiloUsageBar for kilo_usage/hermes/scripts/app.kilo references
resource: agentmemory://observation/obs_mtyduoer_5c9c6c8ae9d3
tags: ["binary string extraction", "KiloUsageBar", "Hermes scripts", "search"]
timestamp: 2026-09-12T12:50:14.151427+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 2
confidence: 1
---
# Summary

Ran strings on the KiloUsageBar artifact and filtered for kilo_usage, hermes/scripts, and app.kilo patterns. Two unique references surfaced: a local status file path under ~/.hermes/scripts and the Kilo credits endpoint, confirming the binary interacts with both.

## Facts
- Matched path /Users/davec/.hermes/scripts/kilo_usage_status.txt
- Matched URL https://app.kilo.ai/credits
- Command ran in /Users/davec/.hermes/scripts with exit code 0

## Concepts
- binary string extraction
- KiloUsageBar
- Hermes scripts

## Files
- `/Users/davec/.hermes/scripts/KiloUsageBar`

_Importance: 2 · Confidence: 1_
