---
type: CommandRun
title: Listed Hermes agent installation directory
description: Explored ~/.hermes/hermes-agent structure and checked for hermes/desktop subdirectory
resource: agentmemory://observation/obs_mvul93pg_ba1896506cc7
tags: ["Python agent framework", "state management system", "hermes desktop agent", "commandrun"]
timestamp: 2026-10-30T06:25:44.444099+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 3
confidence: 1
---
# Summary

A terminal command listed the contents of the Hermes agent installation at ~/.hermes/hermes-agent, revealing a comprehensive Python-based agent framework with extensive state management modules. The secondary attempt to list hermes/desktop returned nothing, indicating that directory does not exist or is empty. This establishes the project layout for future navigation and context.

## Facts
- Hermes agent is installed at ~/.hermes/hermes-agent
- The directory contains many hermes_state_* modules forming a state management system
- Key subdirectories include: web, ui-tui, gateway, providers, plugins, skills, tests, docker, scripts
- Key files include: cli.py, run_agent.py, pyproject.toml, setup.py, justfile, Ruff configs
- The hermes/desktop subdirectory listing produced no output (nonexistent or empty)

## Concepts
- Python agent framework
- state management system
- hermes desktop agent

## Files
- `~/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
