---
type: Error
title: Command failed: himalaya envelope list
description: Terminal execution error with incorrect argument usage
resource: agentmemory://observation/obs_mxp3k9k6_d91f6e07faee
tags: ["CLI argument error", "himalaya CLI", "error"]
timestamp: 2026-12-15T19:31:05.958198+00:00
source: agentmemory
session_id: local-78a62c4d9c93cdc5f197b093897dc978656f22b4d1446d92193e773aac2e2f97
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes for a specific date via the himalaya CLI failed because the 'date' argument is not recognized by the 'envelope list' command. The command syntax needs to be corrected based on the tool's help documentation.

## Facts
- Command attempted: /opt/homebrew/bin/himalaya envelope list --account gmail date 2026-12-15
- Error: unexpected argument 'date' found
- Exit code: 2

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 3 · Confidence: 1_
