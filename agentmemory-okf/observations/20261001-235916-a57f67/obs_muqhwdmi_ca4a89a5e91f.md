---
type: file_write
title: Created request-dump breakdown script for Hermes sessions
description: Python script analyzing ~/.hermes/sessions/request_dump_*.json to size system prompt, tool schemas, and history
resource: agentmemory://observation/obs_muqhwdmi_ca4a89a5e91f
tags: ["Python script", "JSON parsing", "token estimation (chars/3.6)", "LLM request payload analysis", "tool schema overhead", "Hermes session dumps", "file_write"]
timestamp: 2026-10-02T05:01:04.887686+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

A verification script was written to decompose a captured LLM request dump into its system prompt, tool schema, and conversation-history components, producing token-size estimates for each. This helps diagnose prompt/context bloat and compare overhead across requests. The file was created and linted successfully.

## Facts
- Script path: /tmp/hermes-verify-dump.py (resolved to /private/tmp/hermes-verify-dump.py), 1853 bytes written, lint status ok, verified true.
- Script globs ~/.hermes/sessions/request_dump_*.json, sorts by mtime descending, and processes the most recent dump only (dumps[:1]).
- Estimates tokens as len(text)/3.6 (approx 3.6 chars/token) for English/JSON schema comparisons.
- Prints top-level keys, message count, system prompt size in chars/tokens, tool count, per-tool schema token costs (top 15), grouped by tool-name prefix (top 18 groups), non-system history tokens, and a grand total for the request.
- Handles non-string system content via json.dumps and normalizes tool schemas with json.dumps(t).

## Concepts
- Python script
- JSON parsing
- token estimation (chars/3.6)
- LLM request payload analysis
- tool schema overhead
- Hermes session dumps

## Files
- `/tmp/hermes-verify-dump.py`
- `/private/tmp/hermes-verify-dump.py`

_Importance: 4 · Confidence: 1_
