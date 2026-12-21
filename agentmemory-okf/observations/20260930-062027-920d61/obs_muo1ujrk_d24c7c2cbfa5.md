---
type: CommandRun
title: Investigated MOA provider logs for errors and fallbacks
description: grep on ~/.hermes/logs/agent.log, errors.log, desktop.log
resource: agentmemory://observation/obs_muo1ujrk_d24c7c2cbfa5
tags: ["MOA (Mixture of Agents) provider", "credential pool rotation", "model fallback", "APIStatusError", "auxiliary client", "commandrun"]
timestamp: 2026-09-30T11:56:13.321900+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

The agent ran a terminal command to inspect Hermes logs for MOA-related activity. The grep results show 86 MOA lines in agent.log and 31 in errors.log, revealing recurring MOA provider failures, credential rotation, fallback to free kilocode/poolside models, billing/credit refusals, and auxiliary reference models returning 404 because they are no longer free. This matters because it indicates instability in the MOA aggregation pipeline and frequent reliance on fallback providers.

## Facts
- agent.log contains 86 lines matching "moa" (case-insensitive)
- errors.log contains 31 lines matching "moa" (case-insensitive)
- Reference file /Users/davec/.hermes/hermes-agent/agent/moa_loop.py line 1173 in _call_prepared_aggregator appears in stack trace
- MOA provider API calls failed with APIStatusError; credential pool rotated without marking credentials exhausted
- Fallback occurred to kilocode/poolside/laguna-s-2.1:free after primary MOA credential pool was cleared
- Profile default via moa refused for billing/credits
- Auxiliary MOA reference models (nous:meituan/longcat-2.0:free, stepfun/step-3.7-flash:free) failed with 404 "no longer free"
- Local provider moa://local TTFB watchdog raised from 120s to 900s via agent.local_stream_stale_timeout

## Concepts
- MOA (Mixture of Agents) provider
- credential pool rotation
- model fallback
- APIStatusError
- auxiliary client

## Files
- `~/.hermes/logs/agent.log`
- `~/.hermes/logs/errors.log`
- `~/.hermes/logs/desktop.log`
- `~/.hermes/hermes-agent/agent/moa_loop.py`

_Importance: 5 · Confidence: 1_
