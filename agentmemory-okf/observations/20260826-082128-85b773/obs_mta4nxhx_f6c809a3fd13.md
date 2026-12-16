---
type: CommandRun
title: Configure hermes platform_toolsets.teams
description: Attempting to set an empty array for team toolsets in hermes config
resource: agentmemory://observation/obs_mta4nxhx_f6c809a3fd13
tags: ["configuration management", "CLI config", "hermes config", "commandrun"]
timestamp: 2026-08-26T13:26:34.578992+00:00
source: agentmemory
session_id: 20260826_082128_85b773
importance: 5
confidence: 1
---
# Summary

The user attempted to clear the teams toolset configuration. Although the command succeeded and the value was saved, Hermes flagged the key as unrecognized and suggested using platform_hints.teams instead.

## Facts
- Command set platform_toolsets.teams to [] in /Users/davec/.hermes/config.yaml
- Hermes issued a warning that 'platform_toolsets.teams' is not a recognized config key
- Hermes suggested 'platform_hints.teams' as a possible correct key
- The value was successfully saved and retrieved as an empty array

## Concepts
- configuration management
- CLI config
- hermes config

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
