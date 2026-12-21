---
type: file_edit
title: Failed SKILL.md port convention patch: read-before-write required
description: skill_manage patch on local-model-providers SKILL.md rejected
resource: agentmemory://observation/obs_mt92wnwi_72817fc5b18a
tags: ["local model providers", "port conventions", "mutual exclusion", "skill patch read-before-write", "turboquant MLX", "file_edit"]
timestamp: 2026-08-25T19:49:36.640145+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 4
confidence: 1
---
# Summary

A documentation patch attempted to standardize local model provider ports to :8000 for both 14B and 27B models and add pitfall warnings about port synchronization across six locations. The skill_manage tool rejected the write because the SKILL.md content had not been loaded in the current review turn, enforcing a read-before-write requirement via skill_view(name).

## Facts
- Tool: skill_manage, action: patch, skill name: local-model-providers
- Target file: /Users/davec/.hermes/skills/autonomous-ai-agents/local-model-providers/SKILL.md
- Proposed port table change: 14B and 27B both standardized to :8000 (previously :8080 and :8083)
- New content added: slash commands (profile-scoped), port selection heuristic Python snippet, PITFALL about 6+ locations to update when changing provider port, PITFALL about write-protected ~/.hermes/config.yaml, PITFALL about /health OK but completions stall
- Mutual exclusion handled by tq_switch.sh at /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
- Result: success=false; error: refusing background curator patch because SKILL.md content not loaded in this review turn; must call skill_view(name) first
- Error flag: _read_before_write_required = true

## Concepts
- local model providers
- port conventions
- mutual exclusion
- skill patch read-before-write
- turboquant MLX

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/local-model-providers/SKILL.md`

_Importance: 4 · Confidence: 1_
