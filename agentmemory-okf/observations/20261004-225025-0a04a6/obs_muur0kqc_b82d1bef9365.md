---
type: Observation
title: Added launchd ground truth probe to service-debugging skill
description: skill_manage patch on service-debugging documentation
resource: agentmemory://observation/obs_muur0kqc_b82d1bef9365
tags: ["shell script diagnostics", "launchd interpreter", "service debugging", "script de shell diagnóstico", "observation"]
timestamp: 2026-10-05T04:27:21.969623+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 4
confidence: 1
---
# Summary

The service-debugging skill was patched to include a second diagnostic script, `scripts/launchd_ground_truth_probe.sh`, which runs diagnostics under a launchd-spawned interpreter to bypass shell wrappers. This complements the existing `scripts/probe_service.sh` first-pass diagnostic and is meant for Phase 1b troubleshooting when shell probe results appear self-contradictory. The patch was applied successfully with no file path recorded in the result.

## Facts
- Action: patch on skill "service-debugging"
- Added documentation for `scripts/launchd_ground_truth_probe.sh` — runs diagnostic scripts under a launchd-spawned interpreter with a chosen env, bypassing shell wrappers
- Probe writes JSON to `$PROBE_OUT`; intended for Phase 1b when shell probe results look self-contradictory
- Existing `scripts/probe_service.sh` entry retained — prints live worker runtime vs shell, runs endpoint spread, checks auth, counts register/unregister churn
- Operation applied successfully: 1 operation, success=true

## Concepts
- shell script diagnostics
- launchd interpreter
- service debugging
- script de shell diagnóstico

## Files
- `scripts/probe_service.sh`
- `scripts/launchd_ground_truth_probe.sh`

_Importance: 4 · Confidence: 1_
