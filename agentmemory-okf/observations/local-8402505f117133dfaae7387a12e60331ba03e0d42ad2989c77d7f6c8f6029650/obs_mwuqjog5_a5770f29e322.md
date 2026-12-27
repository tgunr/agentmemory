---
type: CommandRun
title: Failed curl JSON parse when querying agent memory observations
description: Post-tool-call hook output showing a terminal command that failed to parse server response
resource: agentmemory://observation/obs_mwuqjog5_a5770f29e322
tags: ["agent memory observations API", "JSON parsing failure", "pipe exit code masking", "commandrun"]
timestamp: 2026-11-24T13:33:38.309076+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

A debugging command attempted to query the local agent memory API for failed compression observations, but the server returned empty or invalid JSON, causing the inline Python parser to crash with JSONDecodeError. The pipeline's exit code was misleadingly 0, so the run must be treated as failed and re-run without piping to capture the real error output.

## Facts
- Tool: terminal; command: curl to http://127.0.0.1:3111/agentmemory/sessions/local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650/observations piped to python3 JSON parser
- Goal: find an observation whose compression.status == 'failed' and print its id, hookType, toolName, and toolOutput length
- Result: json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0) — curl returned empty or non-JSON response
- Pipeline exit_code was 0 because it reflects the last command (head), not the failing curl/python step; run is FAILED until re-run without pipe
- Task ID: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
- Authorization header redacted as [REDACTED_SECRET]

## Concepts
- agent memory observations API
- JSON parsing failure
- pipe exit code masking

## Files
- `/Users/davec/.hermes/tools/python-3.14.9+202****1021-darwin-arm64/lib/python3.14/json/decoder.py`

_Importance: 5 · Confidence: 1_
