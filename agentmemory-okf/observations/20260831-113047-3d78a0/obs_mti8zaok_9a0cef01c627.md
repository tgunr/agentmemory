---
type: FileRead
title: Read Abacus.ai API reference notes
description: Verified endpoint, auth, key format, and scope behavior
resource: agentmemory://observation/obs_mti8zaok_9a0cef01c627
tags: ["Abacus.ai API", "API authentication", "API key scopes", "conversation export", "deployment conversations", "REST endpoints", "fileread"]
timestamp: 2026-09-01T05:49:32.752228+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 3
confidence: 1
---
# Summary

The reference file documents verified Abacus.ai API behavior, including the correct base path, apiKey header authentication, US-only endpoint, s2_ key format, restricted scope, and SDK-confirmed action names. It clarifies that s2_ keys only pass catalog endpoints and that full-scope keys are needed for conversation export.

## Facts
- Base URL is https://api.abacus.ai/api/v1/; /v1/ directly on api.abacus.ai returns marketing HTML.
- Authentication uses the apiKey header; Bearer style is not valid.
- EU endpoint api.eu.abacus.ai does not resolve; US endpoint only.
- API key format is s2_ plus 32 hex characters; stored as ABACUS_API_KEY in ~/.hermes/.env.
- s2_ keys authenticate but are restricted: 200 on listProjects and listUseCases, 403 on chat, deployment, agent, dataset, model, and related endpoints.
- Confirmed SDK action names include listProjects, listUseCases, listDeployments, listDeploymentConversations, getDeploymentConversation, getChatSession, and getChatResponse.
- ChatLLM conversation export path is listDeployments?projectId, then listDeploymentConversations, then getDeploymentConversation.
- Full-scope API key from the console API Keys Dashboard is required for conversation export.

## Concepts
- Abacus.ai API
- API authentication
- API key scopes
- conversation export
- deployment conversations
- REST endpoints

## Files
- `/Users/davec/.hermes/skills/api-key-testing/references/abacus-ai.md`

_Importance: 3 · Confidence: 1_
