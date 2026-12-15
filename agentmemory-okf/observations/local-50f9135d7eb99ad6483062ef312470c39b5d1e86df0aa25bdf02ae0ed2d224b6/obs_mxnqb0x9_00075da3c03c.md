---
type: CommandRun
title: Configure Hermes fallback providers
description: Setting fallback providers via terminal command
resource: agentmemory://observation/obs_mxnqb0x9_00075da3c03c
tags: ["configuration management", "fallback providers", "gateway restart", "module consistency", "commandrun"]
timestamp: 2026-12-14T20:32:13.677074+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 5
confidence: 1
---
# Summary

The user updated the Hermes configuration to include specific fallback providers. A warning was issued indicating that running gateways might be serving outdated modules due to a previous update, suggesting a gateway restart is necessary.

## Facts
- Fallback providers set to: subq, ollama-launch, kilocode
- Configuration saved to /Users/davec/.hermes/profiles/free/config.yaml
- Warning issued: Previous update may have left gateways in a mixed sys.modules state

## Concepts
- configuration management
- fallback providers
- gateway restart
- module consistency

## Files
- `/Users/davec/.hermes/profiles/free/config.yaml`

_Importance: 5 · Confidence: 1_
