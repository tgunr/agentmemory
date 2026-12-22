---
type: Error
title: execute_code blocked fetching remote docs via curl
description: post_tool_call hook on execute_code tool call
resource: agentmemory://observation/obs_mtlp09eo_756dda5c2eb3
tags: ["execute_code sandbox restriction", "single_query_mode approval", "shell approval bypass", "error"]
timestamp: 2026-09-03T15:41:30.141009+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 5
confidence: 1
---
# Summary

A post_tool_call observation recorded that execute_code was denied because it would run arbitrary local Python with subprocess calls that circumvent shell-string approval checks. The attempted command fetched remote billing documentation from kilo.ai and processed it locally. No tool calls were made and the run lasted 0 seconds.

## Facts
- Code attempted to curl https://kilo.ai/docs/gateway/usage-and-billing and pipe HTML to python3 for text extraction
- Execution was blocked: BLOCKED - execute_code runs arbitrary local Python including subprocess calls that bypass shell-string approval checks
- System advised using normal tools instead, or setting approvals.single_query_mode if intentionally trusted
- tool_calls_made: 0, duration_seconds: 0

## Concepts
- execute_code sandbox restriction
- single_query_mode approval
- shell approval bypass

_Importance: 5 · Confidence: 1_
