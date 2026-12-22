---
type: file_edit
title: Restructured skills config section in Hermes profile YAML
description: /Users/davec/.hermes/profiles/default/config.yaml
resource: agentmemory://observation/obs_mta0pwqu_c0b2d0ba6f48
tags: ["YAML config structure", "Hermes profile configuration", "file_edit"]
timestamp: 2026-08-26T11:36:08.451524+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 5
confidence: 1
---
# Summary

A patch edit restructured the Hermes profile config YAML, promoting skills: to a new top-level key with external_dirs nested beneath it, where external_dirs previously sat at the same level as tq-stop. The edit succeeded with lint passing, though a warning notes the file was previously read only partially.

## Facts
- Added skills: as a new top-level key containing external_dirs: ~/sources/hermes-knowledge/skills
- external_dirs was previously a top-level sibling of tq-stop; now nested under skills:
- tq-stop exec command path: bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh stop
- Patch applied successfully; lint status ok
- Warning: file was last read with offset/limit pagination (partial view)

## Concepts
- YAML config structure
- Hermes profile configuration

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
