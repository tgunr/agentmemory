---
type: file_write
title: Created probe script for POST /agentmemory/export
description: Writes /tmp/probe-post.sh to test export pagination and inspect returned file
resource: agentmemory://observation/obs_mt5lcxuk_b71273ad5c03
tags: ["curl API probe", "export pagination", "shell scripting", "file_write"]
timestamp: 2026-08-23T09:15:04.409396+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 4
confidence: 1
---
# Summary

A probe script was created to exercise the agentmemory export endpoint with a large maxSessions value and zero offset. It is intended to verify that the request succeeds, inspect the exported JSON file, and confirm pagination metadata and recent server stderr output.

## Facts
- Wrote 1035 bytes to /tmp/probe-post.sh, resolved to /private/tmp/probe-post.sh
- Script reads AGENTMEMORY_SECRET from ~/.agentmemory/.env and calls POST http://127.0.0.1:3111/agentmemory/export with maxSessions=500 and offset=0
- Script prints the HTTP response, validates the returned path, reports session/observation counts and hasMore, and tails new stderr log lines
- Linting was skipped because no linter is configured for .sh files

## Concepts
- curl API probe
- export pagination
- shell scripting

## Files
- `/tmp/probe-post.sh`

_Importance: 4 · Confidence: 1_
