---
type: CommandRun
title: Inspected egress.py and found its call sites across the codebase
description: Ran sed on src/freefall/safety/egress.py lines 85-125 and grep for egress. references
resource: agentmemory://observation/obs_mxw2rw6m_6271b24974fc
tags: ["safety egress", "local provider fallback", "push to talk", "cfg.decider", "cfg.stt", "commandrun"]
timestamp: 2026-12-20T16:43:25.486434+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

The agent inspected lines 85-125 of src/freefall/safety/egress.py and searched for usages of the egress module across the codebase. The output revealed the keep_unnamed_local function that enforces local-only safety checking and speech-to-text defaults, and identified call sites in session.py, config.py, and stt.py.

## Facts
- Lines 85-125 of src/freefall/safety/egress.py contain keep_unnamed_local and _same functions
- keep_unnamed_local falls back to offline 'local' checker and sets push to talk off when no local speech model is picked
- keep_unnamed_local changes cfg.decider to "local" and cfg.stt to "off" when not in cfg.named
- egress.check is called in src/freefall/server/session.py at lines 1460, 1485, and 1777
- egress is referenced in comments in src/freefall/config.py at lines 93, 233, and 307
- egress.keep_local is referenced in src/freefall/audio/stt.py around line 385
- Command completed with exit code 0 and no errors

## Concepts
- safety egress
- local provider fallback
- push to talk
- cfg.decider
- cfg.stt

## Files
- `src/freefall/safety/egress.py`
- `src/freefall/config.py`
- `src/freefall/server/session.py`
- `src/freefall/audio/stt.py`

_Importance: 4 · Confidence: 1_
