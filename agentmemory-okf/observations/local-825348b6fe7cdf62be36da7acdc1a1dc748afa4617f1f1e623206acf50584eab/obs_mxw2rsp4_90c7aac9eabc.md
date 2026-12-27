---
type: CommandRun
title: Searched decider references in freefall codebase
description: grep for decider patterns in cli.py and project-wide fallbacks
resource: agentmemory://observation/obs_mxw2rsp4_90c7aac9eabc
tags: ["decider fallback pattern", "local offline decider", "免评估器降级", "commandrun"]
timestamp: 2026-12-20T16:43:20.968798+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal grep searched the freefall project for decider usage. The results show a configuration pattern where cfg.decider selects a safety checker/decider, and if the configured vendor lacks an API key, the system silently falls back to an offline 'local' heuristic decider. Relevant code lives in cli.py, decide/base.py, and safety/egress.py.

## Facts
- Command ran in /Users/davec/Work/freefall with exit code 0 and no error
- src/freefall/cli.py:93 reads decider from args; lines 633-638 check vendor key for cfg.decider and fall back to offline 'local' checker if missing
- src/freefall/cli.py:932-936: decider_spec from cfg.decider falls back to \"local\" when key missing, then calls get_decider(decider_spec, cfg)
- src/freefall/decide/base.py documents offline `local` heuristic decider in decide/local.py
- src/freefall/safety/egress.py:107-112 sets cfg.decider = \"local\" when decider not named or not local
- src/freefall/bench_live.py:657 sets cfg.decider = \"local\"
- cli.py lines 985 and 1000 pass decider into downstream functions

## Concepts
- decider fallback pattern
- local offline decider
- 免评估器降级

## Files
- `src/freefall/cli.py`
- `src/freefall/decide/base.py`
- `src/freefall/safety/egress.py`
- `src/freefall/bench_live.py`

_Importance: 4 · Confidence: 1_
