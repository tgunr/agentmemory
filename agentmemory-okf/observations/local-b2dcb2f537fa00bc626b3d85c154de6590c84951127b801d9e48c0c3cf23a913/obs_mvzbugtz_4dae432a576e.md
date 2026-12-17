---
type: CommandRun
title: Himalaya envelope list failed
description: Attempted to list envelopes using himalaya CLI
resource: agentmemory://observation/obs_mvzbugtz_4dae432a576e
tags: ["CLI configuration", "himalaya CLI", "backend configuration", "commandrun"]
timestamp: 2026-11-02T14:01:15.956198+00:00
source: agentmemory
session_id: local-b2dcb2f537fa00bc626b3d85c154de6590c84951127b801d9e48c0c3cf23a913
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes via the himalaya CLI failed because the 'default' account lacks a configured backend. The tool was unable to resolve the 'auto' backend setting.

## Facts
- Command: himalaya envelope list --account default --page-size 30 --json
- Error: No backend matching `auto` is configured for this account
- Exit code: 1

## Concepts
- CLI configuration
- himalaya CLI
- backend configuration

_Importance: 3 · Confidence: 1_
