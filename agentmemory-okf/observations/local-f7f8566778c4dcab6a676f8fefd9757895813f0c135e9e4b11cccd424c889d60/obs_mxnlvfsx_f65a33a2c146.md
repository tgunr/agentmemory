---
type: Error
title: CLI command failure: himalaya envelope list
description: Terminal command failed due to invalid arguments
resource: agentmemory://observation/obs_mxnlvfsx_f65a33a2c146
tags: ["CLI argument error", "himalaya CLI", "command line interface", "error"]
timestamp: 2026-12-14T18:28:08.001022+00:00
source: agentmemory
session_id: local-f7f8566778c4dcab6a676f8fefd9757895813f0c135e9e4b11cccd424c889d60
importance: 3
confidence: 1
---
# Summary

An attempt to list Himalaya envelopes with filtering and formatting flags failed because the '--output' argument is not recognized by the CLI. The tool requires a different syntax or does not support these specific flags for the 'list' subcommand.

## Facts
- Command attempted: himalaya envelope list --account default --output json --page-size 30 after 2026-12-11 order by date desc
- Error: unexpected argument '--output' found
- Exit code: 2
- Valid usage according to error message: himalaya envelope list --account <NAME>

## Concepts
- CLI argument error
- himalaya CLI
- command line interface

_Importance: 3 · Confidence: 1_
