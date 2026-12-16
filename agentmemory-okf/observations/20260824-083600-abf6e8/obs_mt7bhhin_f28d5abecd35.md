---
type: Error
title: computer_use backend unavailable
description: Failed to list applications due to missing Python dependencies
resource: agentmemory://observation/obs_mt7bhhin_f28d5abecd35
tags: ["Python dependency error", "MCP (Model Context Protocol)", "environment configuration", "error"]
timestamp: 2026-08-24T14:14:12.712736+00:00
source: agentmemory
session_id: 20260824_083600_abf6e8
importance: 5
confidence: 1
---
# Summary

The attempt to use the computer_use tool failed because required Python packages are not importable in the current environment. The system suggests installing specific versions of mcp, httpx2, and starlette or reinstalling the driver.

## Facts
- Feature 'tool.computer_use' is unavailable despite reported successful installation.
- Missing dependencies: mcp==2.0.0, httpx2==2.7.0, starlette==1.3.1
- Manual fix requires running: uv pip install 'mcp==2.0.0' 'httpx2==2.7.0' 'starlette==1.3.1'
- Alternative fix for missing binary: hermes computer-use install

## Concepts
- Python dependency error
- MCP (Model Context Protocol)
- environment configuration

_Importance: 5 · Confidence: 1_
