---
type: CommandRun
title: Stable entry point search under ~/.hermes
description: Diagnostic shell command checking Python paths, hermes CLI, env vars, and symlinks
resource: agentmemory://observation/obs_mur9hg4o_13c6c27b4817
tags: ["environment variables", "CLI launcher", "Python interpreter", "symlink", "commandrun"]
timestamp: 2026-10-02T17:53:17.540290+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 4
confidence: 1
---
# Summary

A shell script searched for stable entry points and Python interpreters under ~/.hermes. None of the expected Python paths exist, but the hermes CLI binary was found nested under hermes-agent. Numerous HERMES_* environment variables are configured, and no stable/current symlinks exist under installs.

## Facts
- No Python binaries or venv found at ~/.hermes/bin/python, ~/.hermes/bin/python3, ~/.hermes/venv/bin/python3, or ~/.hermes/current
- hermes launcher exists at /Users/davec/.hermes/hermes-agent/.hermes/bin/hermes
- 45+ HERMES_* environment variables are set (values redacted as <set>)
- No 'current' or 'stable' symlinks found under ~/.hermes/installs
- Command exit code was 0 with no error

## Concepts
- environment variables
- CLI launcher
- Python interpreter
- symlink

## Files
- `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes`

_Importance: 4 · Confidence: 1_
