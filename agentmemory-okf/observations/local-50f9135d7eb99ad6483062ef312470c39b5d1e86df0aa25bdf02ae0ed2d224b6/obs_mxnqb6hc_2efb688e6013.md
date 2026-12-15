---
type: CommandRun
title: Check hermes fallback providers configuration
description: Running terminal command to inspect hermes config
resource: agentmemory://observation/obs_mxnqb6hc_2efb688e6013
tags: ["module version mismatch", "gateway restart", "sys.modules inconsistency", "hermes update", "commandrun"]
timestamp: 2026-12-14T20:32:20.880801+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 6
confidence: 1
---
# Summary

The system is in an inconsistent state where code updates were pulled but gateways were not restarted. This could lead to runtime errors due to mixed module versions in sys.modules. A restart of the gateways or a re-run of the update is required.

## Facts
- Command executed: hermes config get fallback_providers 2&>1
- Warning detected: previous `hermes update` did not restart running gateways
- Gateways potentially serving mixed sys.modules (pre-update and post-update)
- Affected gateways: subq, ollama-launch, kilocode

## Concepts
- module version mismatch
- gateway restart
- sys.modules inconsistency
- hermes update

_Importance: 6 · Confidence: 1_
