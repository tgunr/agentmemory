---
type: discovery
title: Environment and Hermes Agent Directory Inspection
description: Investigating hermes executable path and local hermes filesystem structure
resource: agentmemory://observation/obs_mudtshd8_04a3b9c8ff20
tags: ["pyenv shims", "virtual environment", "directory structure", "hermes-agent", "discovery"]
timestamp: 2026-09-23T08:12:58.217604+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 3
confidence: 1
---
# Summary

The agent executed a command to locate the hermes binary and inspect the .hermes user directory. This reveals the environment setup, specifically the use of pyenv for hermes and the presence of a dedicated virtual environment for the hermes-agent.

## Facts
- The hermes executable is located at /Users/davec/.pyenv/shims/hermes
- Hermes agent virtual environment is located at /Users/davec/.hermes/hermes-agent/.venv
- The .hermes directory contains various configuration files, including config.yaml and auth.json
- Multiple backup files for config.yaml exist in the .hermes directory

## Concepts
- pyenv shims
- virtual environment
- directory structure
- hermes-agent

## Files
- `/Users/davec/.pyenv/shims/hermes`
- `/Users/davec/.hermes/hermes-agent/.venv`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/auth.json`

_Importance: 3 · Confidence: 1_
