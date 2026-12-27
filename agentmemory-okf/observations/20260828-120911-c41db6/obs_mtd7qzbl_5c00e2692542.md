---
type: Error
title: computer_use backend unavailable: missing importable Python packages
description: post_tool_call hook for computer_use list_apps action
resource: agentmemory://observation/obs_mtd7qzbl_5c00e2692542
tags: ["computer_use", "Python package installation", "backend unavailable", "mcp", "httpx2", "error"]
timestamp: 2026-08-28T17:16:14.287144+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

The computer_use tool was invoked to list applications but returned an error stating the backend is unavailable. The underlying Python packages (mcp and httpx2) appear installed but are not importable, possibly requiring a Python restart. The error provides explicit install commands and an alternative hermes command for missing binaries.

## Facts
- Tool: computer_use, action attempted: list_apps
- Error: Feature 'tool.computer_use' unavailable; install reported success but packages still not importable
- Required packages: mcp==2.0.0 and httpx2==2.7.0 (via uv pip install or pip install)
- May require Python restart after installation
- Alternative fix: run `hermes computer-use install` if cua-driver binary is missing

## Concepts
- computer_use
- Python package installation
- backend unavailable
- mcp
- httpx2

_Importance: 5 · Confidence: 1_
