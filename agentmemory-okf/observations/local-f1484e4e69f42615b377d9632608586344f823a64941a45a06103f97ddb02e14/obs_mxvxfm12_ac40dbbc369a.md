---
type: CommandRun
title: Checked Hermes agent memory files and AGENTMEMORY_URL env var
description: Investigating whether agentmemory.json exists or AGENTMEMORY_URL is configured
resource: agentmemory://observation/obs_mxvxfm12_ac40dbbc369a
tags: ["agent memory", "Hermes profiles", "AGENTMEMORY_URL environment variable", "commandrun"]
timestamp: 2026-12-20T14:13:54.373940+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

Executed shell commands to locate agent memory configuration. Neither agentmemory.json file exists in the develop profile or root Hermes directory, and no running Hermes processes have AGENTMEMORY_URL set. Only provider_models_cache.json was found in the develop profile directory. This indicates agent memory persistence is not currently configured via file or environment variable.

## Facts
- ~/.hermes/profiles/develop/agentmemory.json does not exist
- ~/.hermes/agentmemory.json does not exist
- ~/.hermes/profiles/develop/provider_models_cache.json exists (13968 bytes, owner davec:staff, dated Dec 20 08:09)
- No hermes gateway/desktop/agent processes found running with AGENTMEMORY_URL environment variable
- User is davec on macOS (/Users/davec)

## Concepts
- agent memory
- Hermes profiles
- AGENTMEMORY_URL environment variable

## Files
- `~/.hermes/profiles/develop/agentmemory.json`
- `~/.hermes/agentmemory.json`
- `~/.hermes/profiles/develop/provider_models_cache.json`

_Importance: 4 · Confidence: 1_
