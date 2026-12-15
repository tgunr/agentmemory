---
type: CommandRun
title: Himalaya CLI list failed
description: Attempted to list envelopes using himalaya CLI
resource: agentmemory://observation/obs_mwnmbikm_b64ad689f21f
tags: ["CLI configuration", "backend configuration", "himalaya CLI", "commandrun"]
timestamp: 2026-11-19T14:00:55.748082+00:00
source: agentmemory
session_id: local-80bbd7d1e1f2fee3cc61e6d12df67e30ab4cd1f8023f1d08ec90ac04ce5c960e
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes via the Himalaya CLI failed because the 'auto' backend configuration is missing or invalid for the current account. This prevents accessing envelope data through this tool.

## Facts
- Command executed: himalaya --json envelope list --page-size 20
- Exit code: 1
- Error message: No backend matching `auto` is configured for this account

## Concepts
- CLI configuration
- backend configuration
- himalaya CLI

_Importance: 3 · Confidence: 1_
