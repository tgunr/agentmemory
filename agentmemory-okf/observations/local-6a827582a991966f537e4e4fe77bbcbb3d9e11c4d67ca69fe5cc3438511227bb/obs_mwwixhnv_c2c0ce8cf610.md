---
type: CommandRun
title: Git commit fix for agent_init_ollama
description: Fix NameError by importing is_local_endpoint
resource: agentmemory://observation/obs_mwwixhnv_c2c0ce8cf610
tags: ["NameError", "git commit", "pre-commit hooks", "lefthook", "ruff linting", "uv package manager", "commandrun"]
timestamp: 2026-11-25T19:35:58.123731+00:00
source: agentmemory
session_id: local-6a827582a991966f537e4e4fe77bbcbb3d9e11c4d67ca69fe5cc3438511227bb
importance: 5
confidence: 1
---
# Summary

The user committed a fix to agent/agent_init_ollama.py to resolve a NameError where is_local_endpoint() was being called without being imported. The commit was successfully validated by the project's lefthook pre-commit pipeline.

## Facts
- Commit message: fix(model): import is_local_endpoint in agent_init_ollama
- The error was caused by calling is_local_endpoint() without importing it in the Ollama num_ctx init path
- Pre-commit hooks using lefthook and ruff passed successfully
- Environment uses uv 0.13.5 and Python 3.14
- Commit hash: 88c753a5fb

## Concepts
- NameError
- git commit
- pre-commit hooks
- lefthook
- ruff linting
- uv package manager

## Files
- `/Users/davec/.hermes/hermes-agent/agent/agent_init_ollama.py`

_Importance: 5 · Confidence: 1_
