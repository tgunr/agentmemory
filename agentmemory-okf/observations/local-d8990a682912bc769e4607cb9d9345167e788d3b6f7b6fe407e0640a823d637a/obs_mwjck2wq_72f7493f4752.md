---
type: discovery
title: Explore Hermes Agent environment and pm package structure
description: Inspecting virtual environment and package contents
resource: agentmemory://observation/obs_mwjck2wq_72f7493f4752
tags: ["Python virtual environment", "package structure", "cli implementation", "justfile", "discovery"]
timestamp: 2026-11-16T14:16:34.474263+00:00
source: agentmemory
session_id: local-d8990a682912bc769e4607cb9d9345167e788d3b6f7b6fe407e0640a823d637a
importance: 3
confidence: 1
---
# Summary

The agent inspected the local development environment to understand how to manage Python dependencies and the structure of the 'pm' package. It discovered that 'pm' is a collection of modules but lacks a standard __main__.py entry point, suggesting the CLI might be invoked via cli.py.

## Facts
- Virtual environment exists in ~/.hermes/hermes-agent/.venv
- The 'pm' package contains modules for artifact mirroring, environment building, and filesystem operations
- The 'pm' package includes cli.py and client.py
- grep search for 'venv' or 'HERMES_PYTHON' in justfile returned no results
- pm/__main__.py does not exist

## Concepts
- Python virtual environment
- package structure
- cli implementation
- justfile

## Files
- `~/.hermes/hermes-agent/.venv/bin`
- `~/.hermes/hermes-agent/pm/cli.py`
- `~/.hermes/hermes-agent/pm/client.py`
- `~/.hermes/hermes-agent/justfile`

_Importance: 3 · Confidence: 1_
