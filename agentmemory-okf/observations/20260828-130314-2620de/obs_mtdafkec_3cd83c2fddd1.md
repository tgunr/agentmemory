---
type: Error
title: Memory replace failed: missing required content parameter
description: post_tool_call hook for memory tool
resource: agentmemory://observation/obs_mtdafkec_3cd83c2fddd1
tags: ["memory tool replace action", "Hermes cwd auto-relocation", "BARE $@ argv tokenization", "tools/environments/base.py", "error"]
timestamp: 2026-08-28T18:31:20.578136+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 3
confidence: 1
---
# Summary

A memory replacement operation failed because the replace action requires a content parameter rather than old_text/new_text fields. The intended content covered Hermes terminal backend cwd auto-relocation via stdout session-id markers and proper argv token forwarding using BARE $@ instead of $1 for quick-command optional flags.

## Facts
- Memory replace action attempted with old_text/new_text structure but returned error: content is required for 'replace' action
- new_text specified Hermes quick-command optional flags must forward via BARE $@ to preserve per-word argv tokenization; $1 collapses flags like --no-cd into one broken token
- Agent terminal backend auto-relocates cwd by parsing __HERMES_CWD_{sid}__<path>__HERMES_CWD_{sid}__ from stdout in tools/environments/base.py
- CD: <path> is a human hint only, not parsed by the backend
- old_text described workspace org preference: projects/ subfolder per parent and single global KB via problem-remedy-kb with [Epoxy] tag

## Concepts
- memory tool replace action
- Hermes cwd auto-relocation
- BARE $@ argv tokenization
- tools/environments/base.py

## Files
- `tools/environments/base.py`

_Importance: 3 · Confidence: 1_
