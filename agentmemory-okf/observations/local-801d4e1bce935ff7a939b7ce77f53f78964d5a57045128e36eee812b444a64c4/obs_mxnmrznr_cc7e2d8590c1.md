---
type: Error
title: Terminal command failure: himalaya envelope list
description: Failed attempt to list email envelopes with JSON output
resource: agentmemory://observation/obs_mxnmrznr_cc7e2d8590c1
tags: ["CLI argument error", "JSON parsing error", "himalaya CLI", "piped command failure", "error"]
timestamp: 2026-12-14T18:53:26.727365+00:00
source: agentmemory
session_id: local-801d4e1bce935ff7a939b7ce77f53f78964d5a57045128e36eee812b444a64c4
importance: 3
confidence: 1
---
# Summary

An attempt to list email envelopes using 'himalaya' failed due to an invalid command-line argument. This caused the piped Python script to crash while trying to parse the resulting error message as JSON.

## Facts
- Command failed because 'himalaya' does not recognize the '--output' argument
- Python subprocess failed with json.decoder.JSONDecodeError due to receiving error text instead of JSON
- The command attempted to filter envelopes after 2026-12-12

## Concepts
- CLI argument error
- JSON parsing error
- himalaya CLI
- piped command failure

_Importance: 3 · Confidence: 1_
