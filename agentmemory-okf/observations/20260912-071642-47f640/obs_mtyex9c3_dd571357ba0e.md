---
type: CommandRun
title: Inventory of 187 Hermes skills from spillover cache
description: Python script via execute_code parsed a JSON skills cache and listed skill names/descriptions
resource: agentmemory://observation/obs_mtyex9c3_dd571357ba0e
tags: ["Hermes Agent skills", "skill inventory", "JSON parsing", "execute_code", "commandrun"]
timestamp: 2026-09-12T13:20:14.203570+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

A Python script executed through execute_code parsed a JSON spillover cache containing Hermes agent skill definitions and enumerated all 187 skills with brief descriptions. The result was truncated mid-list, so this records the inventory count and representative entries rather than every skill.

## Facts
- Script read /Users/davec/.hermes/cache/spillover/chatcmpl-tool-8e9b63f7080a5461.txt as JSON and accessed its "skills" array.
- Output reported 187 skills total.
- Script printed each skill's name and first 100 characters of its description.
- Observed skills include agentmemory-hermes-integration (must load AGENTMEMORY_SECRET from ~/.agentmemory/.env as fallback), cloudflare, durable-objects, hermes-config-audit, hermes-profile-sync, cross-profile-skills, hermes-slash-command-dispatch, and terminal-tool-selection.
- The printed output was truncated after a subset of skills, so the full 187-entry list is not captured in this observation.

## Concepts
- Hermes Agent skills
- skill inventory
- JSON parsing
- execute_code

## Files
- `/Users/davec/.hermes/cache/spillover/chatcmpl-tool-8e9b63f7080a5461.txt`

_Importance: 3 · Confidence: 1_
