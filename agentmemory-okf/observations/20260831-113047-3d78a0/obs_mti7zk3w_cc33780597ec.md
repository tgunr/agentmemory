---
type: CommandRun
title: Verified Abacus AI API endpoints inline
description: Terminal curl calls to listProjects, listChatSessions, listDeployments
resource: agentmemory://observation/obs_mti7zk3w_cc33780597ec
tags: ["API endpoint verification", "curl HTTP requests", "Abacus AI API", "commandrun"]
timestamp: 2026-09-01T05:21:45.351030+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

Ran inline curl requests against three Abacus AI API endpoints to re-verify connectivity and behavior. Projects and chat sessions responded successfully, while deployments correctly requires a projectId parameter. Confirms API key validity and endpoint expectations.

## Facts
- listProjects returned HTTP 200 with success:true and project "AI Vault" (useCase: CHAT_LLM, created 2026-03-15)
- listChatSessions returned HTTP 200 with an empty result array
- listDeployments returned HTTP 400 with MissingParameterError for required parameter 'projectId'
- API secret was redacted in the command input

## Concepts
- API endpoint verification
- curl HTTP requests
- Abacus AI API

_Importance: 5 · Confidence: 1_
