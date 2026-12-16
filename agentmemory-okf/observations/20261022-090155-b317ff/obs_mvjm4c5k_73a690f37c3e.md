---
type: discovery
title: Environment and Directory Structure Inspection
description: Exploring ~/.hermes directory and Python environment
resource: agentmemory://observation/obs_mvjm4c5k_73a690f37c3e
tags: ["Python virtual environment", "arm64 architecture", "directory structure", "discovery"]
timestamp: 2026-10-22T14:04:33.781566+00:00
source: agentmemory
session_id: 20261022_090155_b317ff
importance: 3
confidence: 1
---
# Summary

The user inspected the Hermes environment to locate the agent's working directory and the Python virtual environment. This provides context on where the agent's files and dependencies are stored.

## Facts
- The directory ~/.hermes contains various metadata, logs, and config files (SOUL.md, config.yaml, auth.json).
- The agent's workspace is located in ~/.hermes/hermes-agent.
- A virtual environment was found at /Users/davec/.hermes/hermes-agent/.venv.
- System architecture is arm64 on Mini.local.
- Python version is 3.14.7.

## Concepts
- Python virtual environment
- arm64 architecture
- directory structure

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/hermes-agent/.venv`
- `~/.hermes/hermes-agent/README.md`

_Importance: 3 · Confidence: 1_
