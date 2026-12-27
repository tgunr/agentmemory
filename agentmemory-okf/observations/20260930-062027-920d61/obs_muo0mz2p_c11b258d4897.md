---
type: FileRead
title: Read oldest 30 lines of Hermes desktop.log
description: Log shows renderer kills, model fallback, and compression failures on 2026-09-24
resource: agentmemory://observation/obs_muo0mz2p_c11b258d4897
tags: ["Hermes desktop renderer crash", "SIGTERM process termination", "model fallback rate limit", "context compression cooldown", "compression model context mismatch", "config.yaml auxiliary.compression", "fileread"]
timestamp: 2026-09-30T11:22:20.302566+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

The oldest portion of desktop.log captures a SIGTERM shutdown of both renderer processes plus backend fallback behavior. It documents repeated model fallbacks from kilo-auto/free to stepfun/step-3.7-flash:free due to rate limits, and a compression subsystem failure: preflight compression aborted on connection error, then blocked by a 30-second cooldown. The log also records an automatic threshold reduction from 222,822 to 128,000 tokens because the apple-fm compression model's context is smaller, recommending a larger compression model in config.yaml.

## Facts
- File read: ~/.hermes/logs/desktop.log (head -30, truncated to 300 chars/line)
- Renderer processes (instance and main) terminated while live: reason=killed, exitCode=15 (SIGTERM) on 2026-09-24T14:43:12
- Hermes backend exit (SIGTERM) ignored as stale
- Model fallback occurred: kilo-auto/free via kilocode rate-limited, fell back to stepfun/step-3.7-flash:free via kilocode; primary later restored
- Preflight compression triggered at ~55,860–56,697 tokens against 55,705 threshold
- Compression aborted due to connection error; no messages dropped
- Compression blocked by cooldown:30 while context over threshold
- Compression model apple-fm has 128,000-token context vs main model's 222,822 threshold; auto-lowered session threshold to 128,000
- Suggested config.yaml fix: set auxiliary.compression.model to a model with 222,822+ context

## Concepts
- Hermes desktop renderer crash
- SIGTERM process termination
- model fallback rate limit
- context compression cooldown
- compression model context mismatch
- config.yaml auxiliary.compression

## Files
- `~/.hermes/logs/desktop.log`

_Importance: 5 · Confidence: 1_
