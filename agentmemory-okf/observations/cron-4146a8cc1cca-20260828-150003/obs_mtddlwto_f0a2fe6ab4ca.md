---
type: CommandRun
title: Attempted to list Himalaya envelopes and search config
description: Checking Himalaya configuration and envelope status
resource: agentmemory://observation/obs_mtddlwto_f0a2fe6ab4ca
tags: ["CLI configuration", "Himalaya", "backend configuration", "commandrun"]
timestamp: 2026-08-28T20:00:15.466004+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_150003
importance: 3
confidence: 1
---
# Summary

The user attempted to inspect Himalaya envelope configurations and search the tool's configuration file for specific settings. The envelope listing failed, suggesting a missing backend configuration or unsupported feature.

## Facts
- The command `himalaya envelope list -a default` failed with an error.
- Error message: "cannot list envelopes: feature not available, or backend configuration for this functionality is not set".
- Grep command for "read" in `~/.config/himalaya/config.toml` returned no results.

## Concepts
- CLI configuration
- Himalaya
- backend configuration

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
