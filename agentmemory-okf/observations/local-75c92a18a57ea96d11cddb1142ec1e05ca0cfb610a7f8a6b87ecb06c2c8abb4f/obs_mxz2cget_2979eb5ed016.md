---
type: CommandRun
title: Inspected Hermes request dump; tool schema data was empty
description: Attempted to quantify MCP vs core tool schema token overhead from session request dumps
resource: agentmemory://observation/obs_mxz2cget_2979eb5ed016
tags: ["Hermes sessions", "request dump", "tool schema token overhead", "MCP tool namespace", "Python heredoc execution", "commandrun"]
timestamp: 2026-12-22T18:54:43.733762+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 2
confidence: 1
---
# Summary

The agent tried to measure tool-schema token overhead by parsing Hermes session request dumps. The dump file contained only HTTP request metadata with an empty body section, so the schema analysis returned zeros. A different data source or the actual request body would be needed to estimate schema token costs.

## Facts
- Command ran a python3 heredoc in ~/.hermes, glob-ing /home/davec/.hermes/sessions/request_dump_local-75c92a18*.json and selecting the newest by mtime.
- Selected file: request_dump_local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f_20261222_125433_886815.json
- Request dump top-level keys were only ['method', 'url', 'headers', 'body'], so no tool schemas or messages were available.
- Tool count was 0, total schema chars 0, messages 0, and system chars 0.
- Command exited 0; output was empty analysis because the dump contained request metadata rather than the full request payload.
- Terminal flagged the heredoc script for execution and auto-approved it under a previously saved 'always' approval.

## Concepts
- Hermes sessions
- request dump
- tool schema token overhead
- MCP tool namespace
- Python heredoc execution

## Files
- `/home/davec/.hermes/sessions/request_dump_local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f_20261222_125433_886815.json`

_Importance: 2 · Confidence: 1_
