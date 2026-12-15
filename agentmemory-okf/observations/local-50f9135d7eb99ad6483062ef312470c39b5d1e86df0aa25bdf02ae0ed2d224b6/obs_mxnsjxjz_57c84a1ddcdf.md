---
type: CommandRun
title: Get Hermes fallback providers configuration
description: Running terminal command to check hermes configuration
resource: agentmemory://observation/obs_mxnsjxjz_57c84a1ddcdf
tags: ["hermes configuration", "gateway restart", "module inconsistency", "sys.modules", "commandrun"]
timestamp: 2026-12-14T21:35:08.447056+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 5
confidence: 1
---
# Summary

The user attempted to retrieve the fallback providers configuration via the hermes CLI. The command returned a warning indicating that the current running gateways are out of sync with the updated code and require a restart to prevent module inconsistency.

## Facts
- Command executed: hermes config get fallback_providers 2&>1
- System warning: A previous `hermes update` was performed but gateways were not restarted.
- Gateways at risk of serving pre-update modules (mixed sys.modules): ollama-launch, kilocode, subq.
- Recommended resolution: Run `hermes update` or `hermes gateway restart`.

## Concepts
- hermes configuration
- gateway restart
- module inconsistency
- sys.modules

_Importance: 5 · Confidence: 1_
