---
type: CommandRun
title: himalaya envelope list failed
description: Attempting to list envelopes via Himalaya CLI
resource: agentmemory://observation/obs_mvxwefcp_2890f365ce4e
tags: ["CLI configuration", "backend configuration", "himalaya CLI", "commandrun"]
timestamp: 2026-11-01T14:01:07.125722+00:00
source: agentmemory
session_id: local-4e518b50071119637b2afc3def90027ea1d3e7d41cfad594fa0fe48f208c8426
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes using the Himalaya CLI failed because the 'default' account lacks a configured backend matching the 'auto' setting. This prevents access to any envelope data via this tool.

## Facts
- Command executed: himalaya envelope list --account default --page-size 30 --json
- Error: No backend matching `auto` is configured for this account
- Exit code: 1

## Concepts
- CLI configuration
- backend configuration
- himalaya CLI

_Importance: 3 · Confidence: 1_
