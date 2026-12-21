---
type: CommandRun
title: Abacus AI API endpoint enumeration returns 404/403 errors
description: Bash loop testing multiple conversation/session endpoints against project 1503feb448
resource: agentmemory://observation/obs_mthi2l5w_f7ec9ed4173c
tags: ["REST API endpoint discovery", "HTTP status codes 403 and 404", "API key authentication", "commandrun"]
timestamp: 2026-08-31T17:16:16.670406+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 3
confidence: 1
---
# Summary

A shell loop probed seven Abacus AI API endpoints for conversation and session listing. Most returned 404 "Action not found", while listChatSessions returned 403 "Invalid API Key". This indicates the queried endpoints likely do not exist under /api/v1 for this project, or the API key lacks permission.

## Facts
- Base URL: https://api.abacus.ai/api/v1, project ID: 1503feb448
- Endpoints tested: listConversations, listChatLLMConversations, listSessions, listChats, listChatSessions, listChatLLMSessions, listConversationsForProject
- Six endpoints returned HTTP 404 with Generic404Error "Action ... not found"
- listChatSessions returned HTTP 403 with GenericPermissionDeniedError "Invalid API Key"
- No valid conversation or session listing endpoint was discovered

## Concepts
- REST API endpoint discovery
- HTTP status codes 403 and 404
- API key authentication

_Importance: 3 · Confidence: 1_
