---
type: CommandRun
title: Hermes gateway config drift causing cron job skips
description: Inspected gateway.error.log for profile loading and model resolution
resource: agentmemory://observation/obs_mta7cmla_7f513d9e83ba
tags: ["Hermes gateway config drift", "cron job unpinned skip", "model resolution", "local MLX model TurboQuant Qwen3-14b-TQ4", "hermes cron edit --provider --model", "commandrun"]
timestamp: 2026-08-26T14:41:46.076236+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

Diagnostic grep of the Hermes gateway log revealed that cron jobs are being skipped because the global inference config drifted since creation. The model changed from tencent/hy3:free to a local TurboQuant Qwen3-14b-TQ4 MLX model at /users/davec/mcp_local/turboquant-mlx-work/qwen3-14b-tq4, and the provider changed from nous to custom. Because job 4146a8cc1cca is unpinned, Hermes skips it to prevent unintended spend; it must be explicitly pinned or restored to run again.

## Facts
- Command grep'd /Users/davec/.hermes/logs/gateway.error.log for profile/config and model resolution entries, plus checked environ of gateway PID 3695
- Gateway instantiates RelayRuntime(profile_key=***) multiple times (2026-08-23 through 2026-08-26), profile key masked in logs
- Cron job '4146a8cc1cca' ('Important-mail monitor') repeatedly skipped due to global inference config drift; job is unpinned
- Model drifted from 'tencent/hy3:free' to '/users/davec/mcp_local/turboquant-mlx-work/qwen3-14b-tq4'; provider drifted from 'nous' to 'custom'; model resolved to 'system'
- No inference call made; skip is intentional to prevent unintended spend until job is pinned or config restored
- Suggested fix: hermes cron edit 4146a8cc1cca --provider <provider> --model <model>
- Model metadata warnings show context length fallback to 256,000 tokens for OpenRouter models when context_length unset in config.yaml

## Concepts
- Hermes gateway config drift
- cron job unpinned skip
- model resolution
- local MLX model TurboQuant Qwen3-14b-TQ4
- hermes cron edit --provider --model

## Files
- `/Users/davec/.hermes/logs/gateway.error.log`
- `/Users/davec/.hermes/hermes-agent/agent/relay_runtime.py`
- `/users/davec/mcp_local/turboquant-mlx-work/qwen3-14b-tq4`

_Importance: 5 · Confidence: 1_
