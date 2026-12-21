---
type: Error
title: computer_use screen capture failed: backend unavailable
description: Screen capture blocked by missing Python dependencies for tool.computer_use
resource: agentmemory://observation/obs_mt7gbovp_217de40aaa6d
tags: ["computer_use tool failure", "screen capture", "Python dependency resolution", "mcp package install", "cua-driver binary", "error"]
timestamp: 2026-08-24T16:29:40.402215+00:00
source: agentmemory
session_id: 20260824_083600_abf6e8
importance: 4
confidence: 1
---
# Summary

A screen capture request through the computer_use tool failed because the tool.computer_use backend is unavailable. The install step reported success but the required Python packages (mcp 2.0.0, httpx2 2.7.0, starlette 1.3.1) are still not importable, likely needing a Python restart. Screen-based verification is therefore unavailable until dependencies are installed/resolved.

## Facts
- Action attempted: capture screen via computer_use (app: screen)
- Error: "computer_use backend unavailable: Feature 'tool.computer_use' unavailable"
- Cause: install reported success but packages still not importable — may require Python restart
- Manual fix packages: mcp==2.0.0, httpx2==2.7.0, starlette==1.3.1
- Install commands: uv pip install 'mcp==2.0.0' 'httpx2==2.7.0' 'starlette==1.3.1' (or pip equivalent)
- Hint: run `hermes computer-use install` if the cua-driver binary is missing

## Concepts
- computer_use tool failure
- screen capture
- Python dependency resolution
- mcp package install
- cua-driver binary

_Importance: 4 · Confidence: 1_
