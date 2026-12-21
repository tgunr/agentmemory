---
type: CommandRun
title: Skill create failed: description exceeds 60-char system-prompt budget
description: skill_manage action=create category=mlops name=tq-serve-debug
resource: agentmemory://observation/obs_mtbdshdb_3bd7b452da3e
tags: ["skill management", "MLOps", "TurboQuant-MLX server debugging", "port mismatch", "double-spawn orphan", "commandrun"]
timestamp: 2026-08-27T10:29:49.677086+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 5
confidence: 1
---
# Summary

An attempt to create the tq-serve-debug MLOps skill failed because its description exceeded the 60-character system-prompt budget. The skill documents diagnosis of TurboQuant-MLX server hangs (port mismatch, double-spawn orphan, memory pressure) and must be rewritten with a one-sentence trigger-first description ending in a period, moving all detail into the skill body.

## Facts
- Skill creation rejected: error states description is 385 chars; new skills must fit a 60-char system-prompt budget (one sentence, trigger first, ends with a period).
- Skill index truncates longer descriptions to 57 chars + '...', destroying routing signal; detail must move into the skill body.
- Skill name: tq-serve-debug; category: mlops; triggers include /tq14, /tq27, /tq08, TurboQuant-MLX local server hangs, chat never returns after model switch, chat/completions 500/timeout.
- Documented root causes: config port mismatch (:8080 vs :8000), double-spawn orphan from tq_switch.sh launchctl/nohup fallback, memory pressure wedge.
- Server: turboquant_mlx.serve / serve_vlm, bound on 127.0.0.1:8000, kept alive by launchd plist com.turboquant.serve (KeepAlive).
- Fix already applied to tq_switch.sh: load best-effort, only nohup manual instance if port still free (curl /v1/models check).

## Concepts
- skill management
- MLOps
- TurboQuant-MLX server debugging
- port mismatch
- double-spawn orphan

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `~/.hermes/profiles/*/config.yaml`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
