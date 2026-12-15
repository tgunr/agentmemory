---
type: discovery
title: Explore Hermes cron and inbox directories
description: Searching for job definitions and inbox triage locations
resource: agentmemory://observation/obs_mxok9dpp_beceff48d95b
tags: ["cron jobs", "inbox triage", "directory structure discovery", "discovery"]
timestamp: 2026-12-15T10:30:45.421862+00:00
source: agentmemory
session_id: local-52f7dfa651a8caf1ca3fd93ac421e24c17c9dc326f53d11e3b61abf9ddf645c6
importance: 3
confidence: 1
---
# Summary

The agent executed a series of find and grep commands to locate cron job definitions and inbox-related files within the ~/.hermes directory. This was done to understand how inbox triage is handled and to identify relevant configuration files.

## Facts
- Found an inbox directory at ~/.hermes/plugin-data/whiteboard/inbox
- Multiple retired cron directories exist under ~/.hermes/_retired/
- Numerous session request dumps are stored in ~/.hermes/sessions/ with 'cron' in the filename

## Concepts
- cron jobs
- inbox triage
- directory structure discovery

## Files
- `~/.hermes/plugin-data/whiteboard/inbox`
- `~/.hermes/sessions/`

_Importance: 3 · Confidence: 1_
