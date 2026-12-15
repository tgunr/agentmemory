---
type: CommandRun
title: Hermes gateway restart interrupted
description: Attempt to restart gateway to resolve mixed module state
resource: agentmemory://observation/obs_mxnqhfdw_196326f44b5b
tags: ["hermes gateway", "mixed sys.modules", "process interruption", "gateway restart", "commandrun"]
timestamp: 2026-12-14T20:37:12.356561+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 5
confidence: 1
---
# Summary

An attempt was made to restart the hermes gateway to fix potential module inconsistencies caused by a recent update. The process was interrupted with exit code 130, likely due to a manual interruption or process signal, failing to complete the restart.

## Facts
- Command executed: hermes -p free gateway restart --yes 2&>1
- Exit code: 130 (Command interrupted)
- System warning: previous update left gateways serving pre-update modules (mixed sys.modules)
- Two live sessions were identified as target for interruption

## Concepts
- hermes gateway
- mixed sys.modules
- process interruption
- gateway restart

_Importance: 5 · Confidence: 1_
