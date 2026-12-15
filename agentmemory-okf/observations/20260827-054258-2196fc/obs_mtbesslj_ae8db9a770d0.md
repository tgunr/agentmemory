---
type: discovery
title: Inspect editable install of hermes_agent
description: Analyzing .pth and finder mapping for hermes-agent package
resource: agentmemory://observation/obs_mtbesslj_ae8db9a770d0
tags: ["editable install", "python namespace packages", "importlib finder", "pth file", "discovery"]
timestamp: 2026-08-27T10:58:03.788804+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 5
confidence: 1
---
# Summary

The user inspected the editable installation mechanism of the hermes_agent package. This revealed how the local development directory is mapped into the Python site-packages via a custom finder and .pth file.

## Facts
- Package is installed in editable mode via a custom finder: __editable___hermes_agent_0_18_2_finder.py
- Source code is located at /Users/davec/.hermes/hermes-agent/
- The package uses a complex namespace mapping for various submodules like acp_adapter, agent, cli, gateway, and plugins
- Specific plugin namespaces are defined, including plugins.kanban, plugins.image_gen, and plugins.browser

## Concepts
- editable install
- python namespace packages
- importlib finder
- pth file

## Files
- `/opt/homebrew/Caskroom/miniconda/base/lib/python3.13/site-packages/__editable__.hermes_agent-0.18.2.pth`
- `/opt/homebrew/Caskroom/miniconda/base/lib/python3.13/site-packages/__editable___hermes_agent_0_18_2_finder.py`
- `/Users/davec/.hermes/hermes-agent/`

_Importance: 5 · Confidence: 1_
