---
type: FileRead
title: Read Hermes config.yaml lines 336-365
description: Configuration for image_gen, kanban, and known_builtin_toolsets
resource: agentmemory://observation/obs_muqmj1ll_0c392cdbad10
tags: ["YAML configuration", "Hermes config", "kanban toolset", "image_gen gateway", "fileread"]
timestamp: 2026-10-02T07:10:40.855800+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 2
confidence: 1
---
# Summary

Read a section of the Hermes YAML configuration file revealing image_gateway and kanban settings, plus the list of built-in CLI toolsets. The read was truncated at line 365 of 1196, indicating more configuration remains to be read.

## Facts
- File path: /Users/davec/.hermes/config.yaml
- Read lines 336-365 of 1196 total lines; output truncated, hint suggests offset=366 to continue
- image_gen.use_gateway is true
- kanban.auto_decompose is true with auto_decompose_per_tick of 3
- kanban.dispatch_in_gateway is true with dispatch_interval_seconds of 60
- kanban.max_in_progress is 1, failure_limit is 1
- known_builtin_toolsets.cli includes: browser, clarify, code_execution, computer_use, connections, context_engine, cronjob, delegation, discord, discord_admin, file, homeassistant, image_gen, kanban

## Concepts
- YAML configuration
- Hermes config
- kanban toolset
- image_gen gateway

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
