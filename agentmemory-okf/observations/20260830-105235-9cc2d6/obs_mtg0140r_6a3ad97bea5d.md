---
type: file_edit
title: Fix optimize.py cache path to use shared get_hermes_home
description: Patch /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py replacing profile-based store logic with _hermes_home.get_hermes_home()
resource: agentmemory://observation/obs_mtg0140r_6a3ad97bea5d
tags: ["Python pathlib path resolution", "Hermes HERMES_HOME and profiles", "Shared config source of truth", "Script caching and re-apply", "file_edit"]
timestamp: 2026-08-30T16:03:28.535479+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 7
confidence: 1
---
# Summary

optimize.py previously computed the suggestion cache from HERMES_HOME/profile assumptions, which failed when HERMES_HOME was set to a root config. The patch centralizes home resolution through the existing _hermes_home.get_hermes_home() helper and stores the cache next to config.yaml, matching what apply_classify.py writes and what the gateway reads.

## Facts
- Replaced local _hermes_root(), _active_profile_name(), and profile-aware _store_path() with an import of get_hermes_home from _hermes_home (commented as import-safe wrapper).
- STORE is now get_hermes_home() / ".optimize_last.json" instead of root/profiles/<name>/.optimize_last.json.
- Rationale: the profile/<name>/.optimize_last.json path is invisible when HERMES_HOME points to the root; the cache must sit beside the live config the gateway reads, get_hermes_home()/config.yaml, so suggestions survive the producing session and re-apply targets the same machine state.
- Patch applied successfully and lint status is ok with no output.

## Concepts
- Python pathlib path resolution
- Hermes HERMES_HOME and profiles
- Shared config source of truth
- Script caching and re-apply

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/_hermes_home.py`

_Importance: 7 · Confidence: 1_
