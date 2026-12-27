---
type: CommandRun
title: Local command dispatch with embedded credentials
description: cURL POST to localhost:63317 invoking optimize command
resource: agentmemory://observation/obs_mt38bm8j_326b243bfb81
tags: ["command dispatch", "local API", "credential exposure", "cURL", "commandrun"]
timestamp: 2026-08-21T17:34:35.342821+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 6
confidence: 1
---
# Summary

A terminal curl command was executed to dispatch an "optimize" command to a local service on port 63317. The command payload contained plaintext credentials for an abacus.ai account along with a target project name and local folder path. The request completed successfully with exit code 0, indicating the dispatch was accepted, but the inclusion of secrets in the command line represents a security exposure.

## Facts
- Tool: terminal; Hook: post_tool_call
- Command sent POST request to http://127.0.0.1:63317/ with JSON-RPC method command.dispatch
- Dispatched command name: optimize; session_id: test_dispatch
- Argument referenced an abacus.ai account, project named Abacus, default profile, and folder /Volumes/AI/Abacus
- Plaintext password was embedded in the command argument and is redacted in this record
- Exit code: 0; no error; empty stdout

## Concepts
- command dispatch
- local API
- credential exposure
- cURL

_Importance: 6 · Confidence: 1_
