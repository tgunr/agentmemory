---
type: Search
title: Searched for request_dump_ transcript references across Python files
description: search_files in /Users/davec/.hermes/hermes-agent with pattern request_dump_
resource: agentmemory://observation/obs_muqiy186_90902c0dd4db
tags: ["search_files", "request_dump_*", "session pruning", "transcript cleanup", "search"]
timestamp: 2026-10-02T05:30:21.748098+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 3
confidence: 1
---
# Summary

The agent ran a file content search for "request_dump_" to locate references to request dump transcript files in the Hermes agent codebase. The search returned 125 total matches across Python files, truncated at 15 results, showing relevant code in state maintenance, gateway run, and sessions modules where request_dump_* transcripts are cleaned up during session pruning.

## Facts
- Searched for pattern "request_dump_" across *.py files in /Users/davec/.hermes/hermes-agent
- Total count 125 matches, results truncated after 15 (offset=15 available)
- Matches found in hermes_state_maintenance.py lines 417-423, gateway/run.py lines 4730-4736, hermes_state_sessions.py line 1583
- request_dump_* files are on-disk transcript files (.json/.jsonl/request_dump_*) removed during pruned session sweeps
- Referenced GitHub issues #54189 and #3015 in matched comments

## Concepts
- search_files
- request_dump_*
- session pruning
- transcript cleanup

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state_maintenance.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`
- `/Users/davec/.hermes/hermes-agent/hermes_state_sessions.py`

_Importance: 3 · Confidence: 1_
