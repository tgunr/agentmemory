---
type: CommandRun
title: Attempted to list Himalaya envelopes
description: Checking account configuration via terminal
resource: agentmemory://observation/obs_mtdaemrp_172e3ba5b4a7
tags: ["himalaya cli", "envelope management", "backend configuration", "commandrun"]
timestamp: 2026-08-28T18:30:36.993790+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_133018
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes for the default account failed due to missing backend configuration or unavailable features in Himalaya. This suggests the tool is either unconfigured or the requested functionality is restricted in the current environment.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account default
- Error received: cannot list envelopes: feature not available, or backend configuration for this functionality is not set
- Exit code of the primary command was 1

## Concepts
- himalaya cli
- envelope management
- backend configuration

_Importance: 3 · Confidence: 1_
