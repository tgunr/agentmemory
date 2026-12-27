---
type: FileRead
title: Viewed tq-serve-debug skill (TurboQuant-MLX server hang debugging)
description: Skill for diagnosing /tq8, /tq14, /tq27 server hangs and 500 errors on macOS
resource: agentmemory://observation/obs_mupvizp3_425f3cd9e605
tags: ["TurboQuant-MLX", "local model server debugging", "launchd double-spawn", "memory pressure wedge", "port mismatch 8080 vs 8000", "fileread"]
timestamp: 2026-10-01T18:34:48.755127+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 3
confidence: 1
---
# Summary

Viewed the tq-serve-debug skill documenting TurboQuant-MLX local server hang diagnosis across 8B/14B/27B models. It lists three prioritized root causes: dead-port config mismatch (8080 vs 8000), double-spawn orphaned process, and memory-pressure eviction on the 32GB Mac, with corresponding fixes and diagnostics.

## Facts
- Skill "tq-serve-debug" v2 by davec; tags: turboquant, mlx, local-model, debugging, macos; related skills: turboquant-mlx-run, hermes-config-audit
- Server is turboquant_mlx.serve (serve_vlm for 27B), launched by /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh, bound on 127.0.0.1:8000, kept alive by launchd plist com.turboquant.serve
- Applies to all model sizes 8B/14B/27B sharing same tq_switch.sh, :8000 port, and failure modes; only model id differs
- Root cause 1 (most common): config provider points at dead :8080 while server binds :8000; live gateway reads GLOBAL ~/.hermes/config.yaml not profiles sub-config; fix base_url to http://127.0.0.1:8000/v1
- Root cause 2: double-spawn wedged orphan leaves ghost process (~8GB, no socket) after OSError [Errno 48] Address already in use; /health and /v1/models answer but chat/completions 500s or hangs
- Fix for double-spawn: launchctl load best-effort, only nohup manual instance if port still free after 2s
- Root cause 3: memory-pressure wedge on 32GB Mac with swap ~15/16GB used and free RAM under 1GB; model weights evicted, serve RSS only few MB instead of expected GBs
- Diagnostic grep: grep -rEn 'turboquant|8080|8000' ~/.hermes/profiles/*/config.yaml

## Concepts
- TurboQuant-MLX
- local model server debugging
- launchd double-spawn
- memory pressure wedge
- port mismatch 8080 vs 8000

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 3 · Confidence: 1_
