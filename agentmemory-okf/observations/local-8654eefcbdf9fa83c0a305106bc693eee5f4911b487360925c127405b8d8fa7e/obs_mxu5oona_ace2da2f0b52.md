---
type: CommandRun
title: SSH search found AgentMemory URL config on mini.local
description: post_tool_call hook output from terminal search for port 3111 / AGENTMEMORY_URL references
resource: agentmemory://observation/obs_mxu5oona_ace2da2f0b52
tags: ["AgentMemory configuration", "AGENTMEMORY_URL environment variable", "localhost:3111 REST API endpoint", "Hermes plugins and profiles", "commandrun"]
timestamp: 2026-12-19T08:29:22.246959+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

A search command executed over SSH on mini.local located all configuration references to the AgentMemory service running on port 3111. The results show AGENTMEMORY_URL is set to http://localhost:3111 in Hermes config files, profile configs, and several Python scripts, but no launchd LaunchAgent plist was found. The command returned exit code 1 despite producing output, likely because the final grep -l for LaunchAgents found no matches.

## Facts
- Command ran via ssh on mini.local searching ~/.hermes and ~/.agentmemory for "3111" or "AGENTMEMORY_URL"
- Found AGENTMEMORY_URL = http://localhost:3111 in ~/.hermes/config.yaml and profiles ctc, default, free, systems
- Found references in ~/.hermes/plugins/agentmemory_observer/__init__.py and multiple scripts under ~/.hermes/scripts/
- .agentmemory/.env has AGENTMEMORY_URL and III_REST_PORT=3111 commented out
- No LaunchAgents plist files matched "3111|agentmemory" (grep -l found nothing)
- Command exited with code 1 (error), likely due to grep -l returning no matches
- AgentMemory REST API base URL is consistently http://localhost:3111 across configs

## Concepts
- AgentMemory configuration
- AGENTMEMORY_URL environment variable
- localhost:3111 REST API endpoint
- Hermes plugins and profiles

## Files
- `/Users/davec/.hermes/plugins/agentmemory_observer/__init__.py`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ctc/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/free/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`
- `/Users/davec/.hermes/scripts/okf_to_agentmemory.py`
- `/Users/davec/.hermes/scripts/am.py`
- `/Users/davec/.hermes/scripts/action.py`
- `/Users/davec/.hermes/scripts/migrate_mcp.py`
- `/Users/davec/.hermes/scripts/am_to_basic_memory.py`
- `/Users/davec/.hermes/scripts/grok_tag.py`
- `/Users/davec/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
