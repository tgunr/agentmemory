---
type: CommandRun
title: Inspected hermes_agent 0.18.2 package metadata
description: site-packages dist-info inspection via terminal
resource: agentmemory://observation/obs_mtbesgjl_a2a64ecdd8bb
tags: ["Python package metadata", "console_scripts entry points", "site-packages dist-info", "commandrun"]
timestamp: 2026-08-27T10:57:48.212832+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to inspect the installed hermes_agent Python package's dist-info metadata, revealing its top-level modules and three CLI entry points. This helps understand the package structure and available commands.

## Facts
- Package hermes_agent version 0.18.2 installed at /opt/homebrew/Caskroom/miniconda/base/lib/python3.13/site-packages/
- top_level.txt lists 23 modules including acp_adapter, agent, cli, hermes_cli, plugins, providers, toolsets, utils
- Three console_scripts entry points: hermes (hermes_cli.main:main), hermes-acp (acp_adapter.entry:main), hermes-agent (run_agent:main)
- RECORD grep for top-level __init__.py returned no matches
- Dist-info directory exists at .../hermes_agent-0.18.2.dist-info

## Concepts
- Python package metadata
- console_scripts entry points
- site-packages dist-info

## Files
- `/opt/homebrew/Caskroom/miniconda/base/lib/python3.13/site-packages/hermes_agent-0.18.2.dist-info`

_Importance: 4 · Confidence: 1_
