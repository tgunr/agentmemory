---
type: FileRead
title: Read optimize.py lines 52-81 in classify skill
description: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/optimize.py
resource: agentmemory://observation/obs_muuwu4jp_0583511ce5f7
tags: ["Python module path constants", "Hermes home directory configuration", "autonomous AI agents", "classify skill", "config caching", "fileread"]
timestamp: 2026-10-05T07:10:18.754076+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 3
confidence: 1
---
# Summary

Read the top portion of optimize.py in the Hermes knowledge classify skill. The module defines path constants for classify.py, apply_classify.py, and a router script in model-selection-routing, then establishes a cache store path next to the live Hermes config using get_hermes_home() so suggestions persist across sessions and re-apply targets consistent machine state.

## Facts
- File has 397 total lines; read lines 52-81 (offset=52, limit=30)
- SKILL_DIR = Path(__file__).resolve().parent
- CLASSIFY_SCRIPT = SKILL_DIR / "classify.py"; APPLY_SCRIPT = SKILL_DIR / "apply_classify.py"
- ROUTER_SCRIPT resolves to SKILL_DIR.parent.parent / "model-selection-routing" / "scripts" / "router.py"
- Imports get_hermes_home from _hermes_home as single source of truth for Hermes home directory
- _store_path() returns get_hermes_home() / ".optimize_last.json"; STORE = _store_path()
- Comment explains caching suggestion next to live config the gateway reads, mirroring apply_classify.py's write target

## Concepts
- Python module path constants
- Hermes home directory configuration
- autonomous AI agents
- classify skill
- config caching

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 3 · Confidence: 1_
