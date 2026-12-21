---
type: file_write
title: Create agentmemory verification script for local search API
description: Python helper to test the agentmemory HTTP search endpoint with local secrets
resource: agentmemory://observation/obs_mti629un_de8b5b55e861
tags: ["agentmemory API", "local HTTP search endpoint", "Bearer token authentication", "Python verification script", "memory retrieval", "file_write"]
timestamp: 2026-09-01T04:27:52.795278+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 3
confidence: 1
---
# Summary

A verification script was created to check that the local agentmemory search API works and returns relevant memories. It queries three topics through the HTTP endpoint and prints compact results for quick inspection. The file is a lightweight diagnostic tool with no persisted secrets.

## Facts
- Wrote a Python script to /tmp/am-verify-claude.py (982 bytes); write verified, lint status ok, resolved path /private/tmp/am-verify-claude.py
- Script reads AGENTMEMORY_SECRET from ~/.agentmemory/.env and authenticates to the local endpoint http://127.0.0.1:3111/agentmemory/search using a Bearer token
- Script queries the search API with "SwiftUI", "Vectric CNC", and "unsub-mail" using limit 5, then prints up to 4 results with their concepts and the first 110 characters of content, or "(no results)"
- No secret value is stored in the file; the credential is loaded at runtime from the user's env file

## Concepts
- agentmemory API
- local HTTP search endpoint
- Bearer token authentication
- Python verification script
- memory retrieval

## Files
- `/tmp/am-verify-claude.py`
- `/private/tmp/am-verify-claude.py`

_Importance: 3 · Confidence: 1_
