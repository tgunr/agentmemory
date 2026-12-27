---
type: CommandRun
title: Local API dispatch returns Method Not Allowed
description: curl POST to 127.0.0.1:57206 command.dispatch endpoint
resource: agentmemory://observation/obs_mt38ojdi_1d61fa649a5a
tags: ["HTTP 405 Method Not Allowed", "localhost API", "curl command dispatch", "credential exposure in command line", "commandrun"]
timestamp: 2026-08-21T17:44:38.162913+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

A terminal curl command attempted to dispatch an optimize command to a local service on port 57206, but the endpoint rejected the POST method with a "Method Not Allowed" response. The command contained sensitive account credentials and a local folder path, which have been redacted for security.

## Facts
- curl POST sent to http://127.0.0.1:57206/ with JSON-RPC command.dispatch method
- Request targeted optimize command with session_id test_dispatch2
- Server responded with {"detail":"Method Not Allowed"} and exit code 0
- Command argument referenced abacus.ai account credentials and /Volumes/AI/Abacus folder path
- Sensitive credentials in command argument have been redacted

## Concepts
- HTTP 405 Method Not Allowed
- localhost API
- curl command dispatch
- credential exposure in command line

_Importance: 5 · Confidence: 1_
