---
type: CommandRun
title: Searched Discord config references and gateway config loader functions
description: Terminal grep in ~/.hermes/hermes-agent gateway directory
resource: agentmemory://observation/obs_mxma91fe_92e9b80bcbac
tags: ["Discord channel link parsing", "gateway config loader", "commandrun"]
timestamp: 2026-12-13T20:15:00.986401+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

Ran a terminal grep to locate Discord-related configuration references and gateway config loader definitions across the Hermes agent codebase. Found DISCORD constant, channel link parsing logic, and three config loader functions spanning config.py, config_loader.py, and run.py.

## Facts
- Command completed with exit_code 0, status ok, duration 183ms
- DISCORD = "discord" constant at gateway/config.py line 252
- discord_channel_id_from_link function at gateway/config.py line 425 with regex at line 422
- load_gateway_config_file at gateway/config_loader.py line 729
- load_gateway_config at gateway/config.py line 938
- load_gateway_config_for_runner at gateway/run.py line 1687

## Concepts
- Discord channel link parsing
- gateway config loader

## Files
- `~/.hermes/hermes-agent/gateway/config.py`
- `~/.hermes/hermes-agent/gateway/config_loader.py`
- `~/.hermes/hermes-agent/gateway/run.py`

_Importance: 4 · Confidence: 1_
