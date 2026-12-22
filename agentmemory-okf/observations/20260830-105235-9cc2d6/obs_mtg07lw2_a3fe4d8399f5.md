---
type: Observation
title: Memory replace failed: MCP config path correction
description: Attempting to replace a stale memory entry about which config.yaml the Desktop MCP panel reads
resource: agentmemory://observation/obs_mtg07lw2_a3fe4d8399f5
tags: ["MCP configuration", "HERMES_HOME", "profile config resolution", "get_hermes_home", "/reload-mcp", "panel UI self-fix", "observation"]
timestamp: 2026-08-30T16:08:31.629658+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 6
confidence: 1
---
# Summary

A memory replacement was attempted to correct an outdated entry claiming the Desktop MCP panel reads profiles/<active>/config.yaml. The operation was rejected because the tool requires an old_text substring and received old_string instead. The corrected knowledge matters because editing the wrong profile config silently leaves the panel unchanged, and the fix also addresses a classify-skill bug where servers lacking an explicit enabled key default ON and are skipped.

## Facts
- memory replace call failed with error: "'replace' needs old_text -- a short unique substring of the entry to replace. None was provided." The call passed old_string instead of old_text.
- Intended correction: Desktop MCP panel reads get_hermes_home()/config.yaml (HERMES_HOME env, else ~/.hermes), NOT profiles/<name>/config.yaml; verified 2026-08 gateway runs with HERMES_HOME==~ and no HERMES_PROFILE, so ROOT config.yaml is live.
- Skill scripts that write MCP flags must resolve via get_hermes_home() (shared classify/scripts/_hermes_home.py) or the apply becomes a silent no-op.
- Reload a changed MCP set via /reload-mcp now in chat, NOT `hermes mcp reload`.
- User prefers self-fixing MCP via the panel UI over agent config edits; when a fix has both paths, offer the UI option.

## Concepts
- MCP configuration
- HERMES_HOME
- profile config resolution
- get_hermes_home
- /reload-mcp
- panel UI self-fix

## Files
- `classify/scripts/_hermes_home.py`

_Importance: 6 · Confidence: 1_
