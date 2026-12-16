---
type: CommandRun
title: Run health and ruff checks
description: Executing code quality scripts via terminal
resource: agentmemory://observation/obs_mwhvky2s_18c6e098ed03
tags: ["code health", "ruff linting", "automated quality checks", "commandrun"]
timestamp: 2026-11-15T13:33:35.228844+00:00
source: agentmemory
session_id: local-636bc6af6dc730e6c8b010af53006adcbdb7354f33c3f775d2d8a59158ddfbe0
importance: 3
confidence: 1
---
# Summary

The user ran a specialized check script to verify code health and Ruff linting status. The check passed successfully with no linting or health issues detected in the 4 files analyzed.

## Facts
- Command: python scripts/check --only ruff,health
- Health status: ok
- Code health: 4 files checked against base commit 15578ef213ef with 0 blocking or advisory issues
- Exit code: 0

## Concepts
- code health
- ruff linting
- automated quality checks

## Files
- `/Users/davec/.hermes/hermes-agent/scripts/check`

_Importance: 3 · Confidence: 1_
