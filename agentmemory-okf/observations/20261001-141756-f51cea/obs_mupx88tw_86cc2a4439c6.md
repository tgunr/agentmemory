---
type: CommandRun
title: Python fixture copy script blocked by Tirith security scan
description: Attempted to run /tmp/hermes-copy-dxf-fixtures.py via a custom Python 3.14 interpreter
resource: agentmemory://observation/obs_mupx88tw_86cc2a4439c6
tags: ["security scanning", "command blocking", "Tirith", "single-query mode", "nested executable analysis", "commandrun"]
timestamp: 2026-10-01T19:22:26.608860+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 5
confidence: 1
---
# Summary

A terminal command to execute a Python fixture-copy script was blocked by the Tirith security scanner before execution. The scanner could not resolve the complete executable body due to nested/dynamic command analysis limits and blocked it because single-query mode has no user present to approve. An alternative approach or config change is needed to run the script.

## Facts
- Command: /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3 /tmp/hermes-copy-dxf-fixtures.py
- Exit code: -1 (blocked, not executed)
- Block reason: Tirith security scan flagged nested executable body that could not be resolved; potential hidden destructive command beyond bounded nested-shell analysis depth
- Single-query mode (-q) runs without user approval, triggering the block
- Suggested config change to allow: approvals.single_query_mode: approve in config.yaml

## Concepts
- security scanning
- command blocking
- Tirith
- single-query mode
- nested executable analysis

## Files
- `/tmp/hermes-copy-dxf-fixtures.py`
- `/Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3`

_Importance: 5 · Confidence: 1_
