---
type: CommandRun
title: Find Grok files and inspect grok_to_okf.py header
description: Locate grok export artifacts and verify adapter script purpose
resource: agentmemory://observation/obs_mtj66m5v_5ee137a98d25
tags: ["Grok export adapter", "OKF bundle", "data migration", "commandrun"]
timestamp: 2026-09-01T21:19:01.547030+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 3
confidence: 1
---
# Summary

Ran a find across Downloads and data for grok-related files, then viewed the first 30 lines of the grok_to_okf.py adapter script. Confirmed the adapter's purpose and the location of existing grok archive artifacts.

## Facts
- Found /Users/davec/Downloads/!PDF/grok_report.pdf
- Found /Users/davec/data/grok-archive with many grok__*.md conversation files
- grok_to_okf.py at ~/.hermes/scripts/grok_to_okf.py is a Grok data-export to OKF v0.1 bundle adapter
- Script reads prod-grok-backend.json from a zip or extracted directory and writes one OKF markdown per conversation into ~/data/consolidated-okf/bundle/ with prefix grok__
- Conversation linear thread is reconstructed from leaf_response_id's path plus leaf itself

## Concepts
- Grok export adapter
- OKF bundle
- data migration

## Files
- `~/.hermes/scripts/grok_to_okf.py`
- `/Users/davec/data/grok-archive`

_Importance: 3 · Confidence: 1_
