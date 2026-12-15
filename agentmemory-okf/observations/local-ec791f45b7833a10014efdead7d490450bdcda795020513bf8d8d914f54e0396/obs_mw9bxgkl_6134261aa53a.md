---
type: CommandRun
title: Himalaya envelope list failed
description: Attempted to list envelopes using himalaya CLI
resource: agentmemory://observation/obs_mw9bxgkl_6134261aa53a
tags: ["CLI configuration", "himalaya", "backend configuration", "commandrun"]
timestamp: 2026-11-09T14:01:17.345547+00:00
source: agentmemory
session_id: local-ec791f45b7833a10014efdead7d490450bdcda795020513bf8d8d914f54e0396
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes via the himalaya CLI failed because the 'default' account lacks a configured backend matching the 'auto' setting. This indicates a configuration issue with the himalaya CLI environment.

## Facts
- Command: himalaya envelope list --account default --page-size 30 --json
- Error: No backend matching `auto` is configured for this account
- Exit code: 1

## Concepts
- CLI configuration
- himalaya
- backend configuration

_Importance: 3 · Confidence: 1_
