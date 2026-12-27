---
type: CommandRun
title: Himalaya envelope list command failed on invalid --output flag
description: Terminal command to list Gmail envelopes after 2026-12-20 exited with error
resource: agentmemory://observation/obs_mxyrtzqe_545cc8832479
tags: ["Himalaya CLI", "email envelope listing", "CLI argument validation error", "JSON output", "commandrun"]
timestamp: 2026-12-22T14:00:26.150628+00:00
source: agentmemory
session_id: local-301f211bf9976f1af2955f032750616f5f1ca18e3f5e57ca654f7b80cefe43fd
importance: 2
confidence: 1
---
# Summary

A terminal command attempted to list Gmail email envelopes using Himalaya with JSON output and a date filter. The CLI rejected the unsupported --output argument and exited with code 2, so no envelope data was returned.

## Facts
- Command run: himalaya envelope list --account gmail --page-size 20 --output json after 2026-12-20
- The command failed with exit code 2; tool output reported: error: unexpected argument '--output' found
- Himalaya usage showed: himalaya envelope list --account <NAME> --page-size <N>
- Usage suggested running with '--help' for more information
- Execution duration was 114 ms and the tool call status was error

## Concepts
- Himalaya CLI
- email envelope listing
- CLI argument validation error
- JSON output

_Importance: 2 · Confidence: 1_
