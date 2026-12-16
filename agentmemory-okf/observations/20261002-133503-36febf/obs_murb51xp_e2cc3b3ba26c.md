---
type: CommandRun
title: Query Hermes skill usage statistics
description: Inspecting metadata for specific skill modules in ~/.hermes/skills/.usage.json
resource: agentmemory://observation/obs_murb51xp_e2cc3b3ba26c
tags: ["skill usage statistics", "metadata inspection", "hermes skills", "commandrun"]
timestamp: 2026-10-02T18:39:38.506154+00:00
source: agentmemory
session_id: 20261002_133503_36febf
importance: 2
confidence: 1
---
# Summary

The agent executed a Python command to parse the local usage JSON for specific skill modules. This provides insight into which capabilities are most frequently utilized and their configuration status.

## Facts
- terminal-tool-selection is pinned and has been used 4 times
- macos-integrations has been used 57 times
- model-selection-routing has been used 38 times
- All queried skills were agent-created or system-managed (created_by is None)

## Concepts
- skill usage statistics
- metadata inspection
- hermes skills

## Files
- `~/.hermes/skills/.usage.json`

_Importance: 2 · Confidence: 1_
