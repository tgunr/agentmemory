---
type: CommandRun
title: AgentMemory configuration found across hermes and kilo configs
description: grep searched ~/.hermes and ~/.config/kilo for agentmemory settings
resource: agentmemory://observation/obs_mxubpp2a_7d3086da0352
tags: ["AgentMemory", "MCP server configuration", "hermes profiles", "kilo editor configuration", "commandrun"]
timestamp: 2026-12-19T11:18:07.138944+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A terminal grep searched for agentmemory configuration in hermes and kilo config files. It found AgentMemory MCP server configured consistently across multiple hermes profiles with URL http://10.1.2.1:3111, and kilo has agentmemory tool definitions pointing to a wrapper script at /Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh. This shows agentmemory infrastructure is wired into both the hermes MCP config and the kilo editor configuration.

## Facts
- ~/.hermes/config.yaml line 460 configures agentmemory with command /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs, enabled: true, lazy: true
- AGENTMEMORY_URL is http://10.1.2.1:3111 in ~/.hermes/config.yaml and all profiles: ctc, default, free, systems
- ~/.config/kilo/kilo.jsonc line 390 references agentmemory wrapper script /Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh
- kilo.jsonc defines agentmemory_memory_* tools at lines 723-744: smart_search, save, recall, lesson_save, lesson_recall, profile, sessions, audit

## Concepts
- AgentMemory
- MCP server configuration
- hermes profiles
- kilo editor configuration

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ctc/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/free/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`
- `/Users/davec/.config/kilo/kilo.jsonc`

_Importance: 4 · Confidence: 1_
