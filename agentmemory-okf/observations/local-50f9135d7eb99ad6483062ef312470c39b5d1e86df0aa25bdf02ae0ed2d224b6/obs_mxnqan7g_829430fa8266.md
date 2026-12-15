---
type: CommandRun
title: Check Hermes fallback providers
description: Executing terminal command to retrieve configuration
resource: agentmemory://observation/obs_mxnqan7g_829430fa8266
tags: ["CLI configuration", "gateway restart", "module mismatch", "hermes", "commandrun"]
timestamp: 2026-12-14T20:31:55.900710+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 5
confidence: 1
---
# Summary

The user attempted to retrieve the fallback providers configuration via the Hermes CLI. The command returned no providers and issued a critical warning that gateways need a restart to align with recently updated code.

## Facts
- Command executed: hermes config get fallback_providers 2&>1
- The command returned an empty list [] for fallback_providers
- System warning detected: previous 'hermes update' did not restart running gateways
- Warning indicates potential mixed sys.modules issue due to outdated running gateways

## Concepts
- CLI configuration
- gateway restart
- module mismatch
- hermes

_Importance: 5 · Confidence: 1_
