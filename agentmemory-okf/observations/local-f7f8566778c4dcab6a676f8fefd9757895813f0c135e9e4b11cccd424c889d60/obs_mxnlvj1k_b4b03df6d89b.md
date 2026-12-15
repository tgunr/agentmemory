---
type: Error
title: Terminal command failure: himalaya syntax error
description: Attempting to list envelopes via himalaya CLI
resource: agentmemory://observation/obs_mxnlvj1k_b4b03df6d89b
tags: ["CLI argument error", "himalaya CLI", "JSON output formatting", "error"]
timestamp: 2026-12-14T18:28:12.200419+00:00
source: agentmemory
session_id: local-f7f8566778c4dcab6a676f8fefd9757895813f0c135e9e4b11cccd424c889d60
importance: 3
confidence: 1
---
# Summary

The attempt to use the himalaya CLI with the '-o' flag for JSON output failed because the argument is not recognized by the tool. This prevents the retrieval of envelope lists for debugging or auditing purposes.

## Facts
- Command attempted: himalaya -o json envelope list --account default --page-size 30 after 2026-12-11 order by date desc
- Error: unexpected argument '-o' found
- Exit code: 2

## Concepts
- CLI argument error
- himalaya CLI
- JSON output formatting

_Importance: 3 · Confidence: 1_
