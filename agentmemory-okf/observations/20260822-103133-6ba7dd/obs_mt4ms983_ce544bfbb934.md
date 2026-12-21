---
type: Error
title: Cross-profile write blocked on Hermes skill script edit
description: Patch to apply_classify.py denied by profile soft guard
resource: agentmemory://observation/obs_mt4ms983_ce544bfbb934
tags: ["Hermes profile isolation", "cross-profile guard", "config path resolution", "HERMES_HOME environment variable", "defense-in-depth", "error"]
timestamp: 2026-08-22T17:07:12.432833+00:00
source: agentmemory
session_id: 20260822_103133_6ba7dd
importance: 5
confidence: 1
---
# Summary

A patch to make CONFIG_PATH honor the HERMES_HOME environment variable in the classify skill's apply_classify.py script was rejected by the cross-profile soft guard. The target file resides in the 'default' Hermes profile while the session runs under 'develop', so the write would only affect future sessions of the other profile. The change can proceed only after user confirmation, either by retrying with cross_profile=True or via the terminal tool.

## Facts
- Attempted patch (mode=replace) on /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py
- Change: replaced `CONFIG_PATH = Path.home() / ".hermes" / "config.yaml"` with an env-aware version using `os.environ.get("HERMES_HOME", Path.home() / ".hermes")` joined to `config.yaml`
- Edit was blocked because the file belongs to Hermes profile 'default' while the agent runs under profile 'develop'
- Guard message: editing another profile's skills/ affects that profile's future sessions, not the current one; confirm with user first
- Bypass requires retrying the call with `cross_profile=True` after explicit user direction
- Guard is described as defense-in-depth, not a security boundary (terminal tool can bypass)

## Concepts
- Hermes profile isolation
- cross-profile guard
- config path resolution
- HERMES_HOME environment variable
- defense-in-depth

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 5 · Confidence: 1_
