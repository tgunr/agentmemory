---
type: file_edit
title: Update SKILL.md with external platform adapter documentation
description: Documenting Grok to OKF normalization process
resource: agentmemory://observation/obs_mthhpu53_07347cdc4470
tags: ["OKF v0.1", "data normalization", "platform adapters", "Mongo timestamp conversion", "file_edit"]
timestamp: 2026-08-31T17:06:21.779912+00:00
source: agentmemory
session_id: 20260831_113639_4c9b39
importance: 4
confidence: 1
---
# Summary

The documentation for the okf-agentmemory-index skill was updated to include details on how external platform data (specifically Grok) is normalized into the OKF format. This clarifies the role of the Grok adapter and the directory structure used for consolidated data.

## Facts
- External exports are normalized to OKF v0.1 using adapters in ~/.hermes/scripts/
- Consolidated files are written to ~/data/consolidated-okf/bundle/
- grok_to_okf.py processes Grok export zips, converts Mongo timestamps, and emits grok__<cid>.md files
- The indexer's detect_source() supports prefixes: hermes, kilo, abacus, grok, chatgpt, claude

## Concepts
- OKF v0.1
- data normalization
- platform adapters
- Mongo timestamp conversion

## Files
- `SKILL.md`

_Importance: 4 · Confidence: 1_
