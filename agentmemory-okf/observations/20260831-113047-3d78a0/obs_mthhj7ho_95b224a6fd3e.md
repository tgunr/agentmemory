---
type: CommandRun
title: Abacus AI listProjects API call and token length check
description: terminal post_tool_call hook
resource: agentmemory://observation/obs_mthhj7ho_95b224a6fd3e
tags: ["REST API", "API authentication header", "Abacus AI", "cURL HTTP request", "commandrun"]
timestamp: 2026-08-31T17:01:12.489513+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

A terminal command checked the length of a secret-like string and then called the Abacus AI listProjects API, returning two CHAT_LLM projects. The secret header was redacted and the response was byte-truncated, so the full project list was not captured.

## Facts
- Measured a secret-like string as 35 characters using printf piped to wc -c
- Invoked GET https://api.abacus.ai/api/v1/listProjects via curl with an authorization header redacted as [REDACTED_SECRET]
- API returned success:true with a project list, output truncated to 250 bytes
- Returned projects include AI Vault (projectId 1503feb448) and chatllm-teams (projectId 14dbc716dc)
- Both projects have useCase and problemType CHAT_LLM; AI Vault createdAt is 2026-03-15T23:47:02+00:00

## Concepts
- REST API
- API authentication header
- Abacus AI
- cURL HTTP request

_Importance: 5 · Confidence: 1_
