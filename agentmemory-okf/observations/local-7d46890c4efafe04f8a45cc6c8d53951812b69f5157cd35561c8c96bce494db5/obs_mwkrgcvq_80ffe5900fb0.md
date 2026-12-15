---
type: CommandRun
title: Himalaya CLI execution failed
description: Attempted to list envelopes via terminal
resource: agentmemory://observation/obs_mwkrgcvq_80ffe5900fb0
tags: ["CLI configuration", "backend configuration", "himalaya", "commandrun"]
timestamp: 2026-11-17T14:01:21.202795+00:00
source: agentmemory
session_id: local-7d46890c4efafe04f8a45cc6c8d53951812b69f5157cd35561c8c96bce494db5
importance: 3
confidence: 1
---
# Summary

The attempt to retrieve envelope data using the Himalaya CLI failed because no backend is configured for the current account. This prevents further interaction with the envelope service via this tool.

## Facts
- Command executed: himalaya --json envelope list --page-size 10
- Error received: No backend matching `auto` is configured for this account
- Exit code: 1

## Concepts
- CLI configuration
- backend configuration
- himalaya

_Importance: 3 · Confidence: 1_
