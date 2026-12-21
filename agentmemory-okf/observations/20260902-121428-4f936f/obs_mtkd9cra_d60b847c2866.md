---
type: task
title: Hermes quick-command dispatcher memory updated
description: Memory entry replaced with command expansion and syntax details
resource: agentmemory://observation/obs_mtkd9cra_d60b847c2866
tags: ["Hermes quick commands", "dispatcher argument expansion", "session transfer", "optimize.py --apply-last", "hermes config set", "task"]
timestamp: 2026-09-02T17:24:52.816413+00:00
source: agentmemory
session_id: 20260902_121428_4f936f
importance: 5
confidence: 1
---
# Summary

The Hermes quick-command dispatcher memory entry was replaced to document argument expansion limits ($1/$@ only), session-transfer syntax, and the /apply and /apply-show commands backed by optimize.py. It also notes that config must be set via hermes config set since the patch tool refuses config.yaml.

## Facts
- Dispatcher expands only $1 and $@; $2/$3 pass through literally
- /session-transfer <session_id_or_this> <target_profile> [project_name]
- /apply = optimize.py --apply-last (applies last /optimize suggestion, not dry-run)
- /apply-show = --last (safe)
- Config via hermes config set quick_commands.<n>.* (patch tool refuses config.yaml)
- Memory usage: 98% — 4,041/4,096 chars, 14 entries

## Concepts
- Hermes quick commands
- dispatcher argument expansion
- session transfer
- optimize.py --apply-last
- hermes config set

## Files
- `memory`

_Importance: 5 · Confidence: 1_
