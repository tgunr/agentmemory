---
type: CommandRun
title: Discovered runs_dir telemetry and JSONL session logging
description: grep over freefall codebase for runs_dir, recorder, jsonl references
resource: agentmemory://observation/obs_mxxavbwl_49ff528dcd8f
tags: ["telemetry", "JSONL session logging", "runs_dir configuration", "freefall server", "commandrun"]
timestamp: 2026-12-21T13:17:48.933868+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

Ran a grep to map where runs_dir and JSONL telemetry are used across the freefall codebase. Found that runs_dir is a configurable path (default "runs") validated in config.py, and Telemetry writes one JSONL timing log per app session named by session ID. The CLI exposes --runs-dir for both general and serve subcommands.

## Facts
- runs_dir config default is "runs" in src/freefall/config.py:292; blank raises ConfigError at lines 598-599
- Telemetry class in src/freefall/telemetry.py:23 takes runs_dir, clock, session_id, enabled; writes to {runs_dir}/{session_id}.jsonl
- Session log filename pattern is YYYYMMDD-HHMMSS-xxxxxx.jsonl defined in src/freefall/datadir.py:29 LOG_NAME regex
- Telemetry instantiated in src/freefall/server/session.py:392 and src/freefall/cli.py:925 using cfg.runs_dir
- CLI --runs-dir argument defined at src/freefall/cli.py:1499 and serve subcommand at line 1569; JSONL files globbed at line 1315
- Command completed successfully in 266ms with exit_code 0

## Concepts
- telemetry
- JSONL session logging
- runs_dir configuration
- freefall server

## Files
- `src/freefall/config.py`
- `src/freefall/telemetry.py`
- `src/freefall/server/session.py`
- `src/freefall/cli.py`
- `src/freefall/datadir.py`

_Importance: 5 · Confidence: 1_
