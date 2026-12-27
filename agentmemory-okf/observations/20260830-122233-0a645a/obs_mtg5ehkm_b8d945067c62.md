---
type: CommandRun
title: Dashboard chat API returns unauthenticated error
description: SSH to pve.local and probed local dashboard API on port 9119
resource: agentmemory://observation/obs_mtg5ehkm_b8d945067c62
tags: ["SSH", "curl", "cookie-based authentication", "local LLM gateway", "dashboard API", "commandrun"]
timestamp: 2026-08-30T18:33:50.707182+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A diagnostic probe over SSH to pve.local attempted to reach a local dashboard API on port 9119. The root endpoint returned no content, while the chat completion endpoint rejected the request because no authentication cookie was present. This indicates the local LLM gateway is reachable but requires a valid session cookie before chat requests succeed.

## Facts
- SSH to pve.local succeeded and ran curl commands against http://127.0.0.1:9119/
- GET http://127.0.0.1:9119/ returned empty output when listing available chat endpoints
- POST http://127.0.0.1:9119/api/chat with JSON message returned {"error":"unauthenticated","detail":"Unauthorized","reason":"no_cookie","login_url":"/login"}
- The chat endpoint requires an authentication cookie; no_cookie indicates the session cookie was missing

## Concepts
- SSH
- curl
- cookie-based authentication
- local LLM gateway
- dashboard API

_Importance: 5 · Confidence: 1_
