---
type: CommandRun
title: Diagnostic check of agentmemory service
description: Attempted to export memory and check health via curl
resource: agentmemory://observation/obs_mxn1mlj3_9dbbe2673101
tags: ["HTTP 401 Unauthorized", "service diagnostics", "agentmemory", "commandrun"]
timestamp: 2026-12-14T09:01:23.199244+00:00
source: agentmemory
session_id: local-f940cf9323749adfb8b9091a86183d48375184ab3b8492ea086edb78507f05c2
importance: 3
confidence: 1
---
# Summary

A diagnostic command was executed to check the status of the agentmemory service. The export request failed due to lack of authentication, and the service is confirmed to be listening on port 3111.

## Facts
- The service at http://127.0.0.1:3111/agentmemory/export returned HTTP 401 Unauthorized.
- The health check endpoint returned no visible output between separators.
- Process 'iii' with PID 83311 is listening on port 3111.

## Concepts
- HTTP 401 Unauthorized
- service diagnostics
- agentmemory

_Importance: 3 · Confidence: 1_
