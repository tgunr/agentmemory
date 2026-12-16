---
type: CommandRun
title: List email envelopes using Himalaya
description: Retrieving paginated email envelope metadata
resource: agentmemory://observation/obs_mxonhw5k_3e4d206b8eba
tags: ["email envelope", "CLI pagination", "himalaya cli", "commandrun"]
timestamp: 2026-12-15T12:01:21.416006+00:00
source: agentmemory
session_id: local-9e27fb11fdf2ef9d17433c21330bf45e8b8664d3c0a8ae378db6a44a3ff408a3
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to list email envelopes using the Himalaya CLI. The output provides metadata (ID, message-id, subject, from, to, date) for several emails across multiple pages to inspect the inbox state.

## Facts
- Command used: himalaya envelope list --account default --page-size 25
- Retrieved envelopes for pages 2 and 3
- Sample envelope IDs: 368894, 368893, 368892, 368891, 368890
- Notable email subjects: "Follow up on Qdrant security incident", "Cyberattack Wave Forces Social Security’s Hand"

## Concepts
- email envelope
- CLI pagination
- himalaya cli

## Files
- `N/A`

_Importance: 2 · Confidence: 1_
