---
type: file_edit
title: Update CONFIG_PATH to honor HERMES_HOME environment variable
description: classify/apply_classify.py profile-aware config resolution
resource: agentmemory://observation/obs_mt4mxiu0_c7839dcf2a85
tags: ["environment variable configuration", "profile-aware config resolution", "HERMES_HOME", "file_edit"]
timestamp: 2026-08-22T17:11:18.164924+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 5
confidence: 1
---
# Summary

The patch made apply_classify.py profile-aware by resolving config.yaml via the HERMES_HOME environment variable, falling back to ~/.hermes/config.yaml when unset. This allows the gateway/TUI/CLI to point scripts at the active profile's config (e.g. ~/.hermes/profiles/develop) while preserving default-profile behavior.

## Facts
- Added import os to apply_classify.py
- Changed CONFIG_PATH from Path.home() / ".hermes" / "config.yaml" to Path(os.environ.get("HERMES_HOME", Path.home() / ".hermes")) / "config.yaml"
- Modified file: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py
- Lint status: ok
- Warning: file was previously read with offset/limit pagination (partial view)

## Concepts
- environment variable configuration
- profile-aware config resolution
- HERMES_HOME

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 5 · Confidence: 1_
