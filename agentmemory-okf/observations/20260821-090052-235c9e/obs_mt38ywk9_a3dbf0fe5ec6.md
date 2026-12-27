---
type: Search
title: tui_gateway package not found in venv site-packages
description: /Users/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/
resource: agentmemory://observation/obs_mt38ywk9_a3dbf0fe5ec6
tags: ["Python package installation", "venv site-packages", "tui_gateway", "package discovery", "search"]
timestamp: 2026-08-21T17:52:41.814537+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 3
confidence: 1
---
# Summary

The agent checked whether the tui_gateway Python package is installed in the project virtual environment. Both the direct directory listing and the case-insensitive grep for 'tui' in site-packages returned no matches, only the echo separator, confirming the package is absent from the environment.

## Facts
- Command attempted to list tui_gateway directory and grep for 'tui' packages in site-packages
- Output contained only the '---' separator, meaning tui_gateway directory does not exist and no tui-* packages are installed
- Exit code was 0 with no error output
- Python environment: python3.11 venv at /Users/davec/.hermes/hermes-agent/venv/

## Concepts
- Python package installation
- venv site-packages
- tui_gateway
- package discovery

## Files
- `/Users/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/tui_gateway/`
- `/Users/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/`

_Importance: 3 · Confidence: 1_
