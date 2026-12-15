---
type: CommandRun
title: System Environment and Agent Version Check
description: Running diagnostic commands to verify Hermes Agent version and health
resource: agentmemory://observation/obs_mxnivzp3_d9f8868d7d6a
tags: ["system diagnostics", "agent versioning", "environment inspection", "commandrun"]
timestamp: 2026-12-14T17:04:34.935916+00:00
source: agentmemory
session_id: local-09a88c3af84e95e5526b8b90dfbada3e5b2846896001c12df51ef56f7e5905da
importance: 3
confidence: 1
---
# Summary

The system executed a multi-part command to gather environment details, including the agent version, installation path, and local API status. This establishes the baseline versioning and installation context for the current session.

## Facts
- Hermes Agent version: v0.22.5+3100.g97b7187.dirty (2026.9.24)
- Install directory: /Users/davec/.hermes/hermes-agent
- Local API health check returned "0.0.0" (likely indicating uninitialized or empty response)
- Agent was installed via git

## Concepts
- system diagnostics
- agent versioning
- environment inspection

## Files
- `~/.hermes/hermes-agent/version.json`

_Importance: 3 · Confidence: 1_
