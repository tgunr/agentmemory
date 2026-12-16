---
type: Error
title: computer_use tool failure
description: Backend unavailable due to missing or unimportable Python dependencies
resource: agentmemory://observation/obs_mt7bha8k_bb198e196f80
tags: ["dependency management", "Python environment configuration", "computer_use backend", "error"]
timestamp: 2026-08-24T14:14:03.258349+00:00
source: agentmemory
session_id: 20260824_083600_abf6e8
importance: 5
confidence: 1
---
# Summary

An attempt to capture the screen via computer_use failed because the necessary Python environment is not correctly configured. The error suggests that a Python restart or manual installation of specific mcp, httpx2, and starlette versions is required.

## Facts
- The 'computer_use' tool failed during a screen capture attempt.
- The backend is unavailable because packages are not importable despite reported installation success.
- Required manual installation command: uv pip install 'mcp==2.0.0' 'httpx2==2.7.0' 'starlette==1.3.1'
- Potential fix for missing binary: run `hermes computer-use install`

## Concepts
- dependency management
- Python environment configuration
- computer_use backend

_Importance: 5 · Confidence: 1_
