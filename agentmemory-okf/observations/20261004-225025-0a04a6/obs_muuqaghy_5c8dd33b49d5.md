---
type: FileRead
title: Read hermes_agent 0.20.0 editable module finder
description: /Users/davec/.venv/lib/python3.13/site-packages/__editable___hermes_agent_0_20_0_finder.py
resource: agentmemory://observation/obs_muuqaghy_5c8dd33b49d5
tags: ["editable install / PEP 660 module finder", "Python import system", "hermes_agent package structure", "fileread"]
timestamp: 2026-10-05T04:07:03.426797+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 4
confidence: 1
---
# Summary

Read the auto-generated editable finder for the hermes_agent 0.20.0 package. The file exposes the complete module-to-path mapping used by Python's import system to locate the editable install, revealing the project's package layout under /Users/davec/.hermes/hermes-agent/. This matters because it documents every importable module and namespace package in the Hermes agent codebase.

## Facts
- File is a PEP 660 editable-install finder generated for hermes_agent version 0.20.0
- MAPPING dictionary maps 35 top-level module names (e.g., agent, cli, gateway, plugins, providers, tools) to directories under /Users/davec/.hermes/hermes-agent/
- NAMESPACES dictionary maps namespace packages (e.g., tools.wakewords, plugins.platforms, hermes_cli.web_dist) to their physical paths
- All module paths resolve into the /Users/davec/.hermes/hermes-agent/ source tree
- Finder imports ModuleSpec, PathFinder, spec_from_file_location from importlib to support editable imports

## Concepts
- editable install / PEP 660 module finder
- Python import system
- hermes_agent package structure

## Files
- `/Users/davec/.venv/lib/python3.13/site-packages/__editable___hermes_agent_0_20_0_finder.py`

_Importance: 4 · Confidence: 1_
