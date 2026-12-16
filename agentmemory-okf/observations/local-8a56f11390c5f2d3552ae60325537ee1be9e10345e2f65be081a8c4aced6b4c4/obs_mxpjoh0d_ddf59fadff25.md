---
type: Error
title: Terminal command failure: himalaya message read
description: Invalid argument usage in himalaya CLI
resource: agentmemory://observation/obs_mxpjoh0d_ddf59fadff25
tags: ["CLI argument parsing", "himalaya CLI", "command line interface", "error"]
timestamp: 2026-12-16T03:02:16.093172+00:00
source: agentmemory
session_id: local-8a56f11390c5f2d3552ae60325537ee1be9e10345e2f65be081a8c4aced6b4c4
importance: 3
confidence: 1
---
# Summary

An attempt to read a specific Gmail message using the himalaya CLI failed due to incorrect syntax. The tool expected the ID as a positional argument rather than a flagged argument.

## Facts
- Command executed: /opt/homebrew/bin/himalaya message read --account gmail --id 114536 --json
- Error: unexpected argument '--id' found
- Correct usage pattern: himalaya message read --account <NAME> <ID>
- Exit code: 2

## Concepts
- CLI argument parsing
- himalaya CLI
- command line interface

_Importance: 3 · Confidence: 1_
