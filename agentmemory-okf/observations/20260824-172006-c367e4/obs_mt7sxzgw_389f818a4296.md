---
type: Error
title: computer_use backend unavailable
description: Failed to execute capture action in Terminal
resource: agentmemory://observation/obs_mt7sxzgw_389f818a4296
tags: ["computer_use", "Python dependency management", "mcp", "httpx2", "error"]
timestamp: 2026-08-24T22:22:55.948251+00:00
source: agentmemory
session_id: 20260824_172006_c367e4
importance: 6
confidence: 1
---
# Summary

An attempt to capture the terminal screen via the computer_use tool failed due to a backend environment issue. The error indicates missing or non-importable Python dependencies and suggests specific installation commands or a binary installation via hermes.

## Facts
- Feature 'tool.computer_use' is currently unavailable
- Python packages 'mcp' and 'httpx2' are not importable despite reported installation success
- Required versions: mcp==2.0.0 and httpx2==2.7.0
- Suggested manual fix: uv pip install 'mcp==2.0.0' 'httpx2==2.7.0' or pip install 'mcp==2.0.0' 'httpx2==2.7.0'
- Alternative fix if binary missing: run `hermes computer-use install`

## Concepts
- computer_use
- Python dependency management
- mcp
- httpx2

_Importance: 6 · Confidence: 1_
