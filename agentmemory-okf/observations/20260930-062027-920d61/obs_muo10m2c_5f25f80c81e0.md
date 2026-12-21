---
type: CommandRun
title: Hermes fallback, compression, and context engine diagnostics
description: Checked Hermes config and logs for model fallback and context compression activity
resource: agentmemory://observation/obs_muo10m2c_5f25f80c81e0
tags: ["model fallback", "rate limit", "provider quota or billing exhaustion", "context compression", "context engine errors", "Hermes configuration and logs", "commandrun"]
timestamp: 2026-09-30T11:32:56.626600+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

Diagnostics showed repeated model fallbacks across kilocode, custom, nous, and MoA providers, including rate limits, timeouts, provider failures or overloads, and MoA billing or quota exhaustion. A high count of context-compression banners plus context engine "default not found" errors suggests active compression-loop and context-engine issues that may affect reliability.

## Facts
- Config grep for model/provider/MoA showed line 1 "moa:" and line 65 "model:" without printed values in the captured output.
- The command reported 23 "Model fallback" occurrences in ~/.hermes/logs/desktop.log.
- Most common fallback: 8 times kilo-auto/free via kilocode unavailable (rate limit), using stepfun/step-3.7-fla.
- Second: 6 times poolside/laguna-s-2.1:free via kilocode unavailable (rate limit), using stepfun/ (truncated in log output).
- 3 times Qwen3.5-0.8B-BF16 via custom unavailable (request timeout), using kilo-auto/free.
- 2 times tencent/hy3:free via nous unavailable (provider failure), using poolside/laguna- (truncated).
- 2 times kilo-auto/efficient via kilocode unavailable (provider overloaded), using poolsi (truncated).
- 2 times default via moa unavailable (billing or quota exhausted), using poolside/laguna- (truncated).
- The command reported 206 "Compacting context" occurrences in ~/.hermes/logs/desktop.log.
- The command reported 56 occurrences of "Context engine 'default' not found" in ~/.hermes/logs/errors.log.

## Concepts
- model fallback
- rate limit
- provider quota or billing exhaustion
- context compression
- context engine errors
- Hermes configuration and logs

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/logs/desktop.log`
- `~/.hermes/logs/errors.log`

_Importance: 5 · Confidence: 1_
