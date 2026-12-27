---
type: discovery
title: Abacus.ai API key testing notes viewed
description: skill_view of references/abacus-ai.md
resource: agentmemory://observation/obs_mthicrfm_bccee9a913ff
tags: ["Abacus.ai API", "API key authentication", "s2_ key scope", "REST API endpoints", "conversation export", "discovery"]
timestamp: 2026-08-31T17:24:11.359910+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 4
confidence: 1
---
# Summary

The agent viewed the api-key-testing skill reference containing verified Abacus.ai API notes dated 2026-08-31. It documents that s2_ prefixed keys authenticate but carry a narrow scope limited to catalog endpoints, while a full-scope console key is needed for conversation export. This matters because any future Abacus.ai integration must obtain the correct key type and use the apiKey header against the /api/v1/ base.

## Facts
- Base URL is https://api.abacus.ai/api/v1/; /v1/ directly on api.abacus.ai returns marketing HTML 404
- Auth uses the apiKey header, not Bearer; EU endpoint api.eu.abacus.ai does not resolve
- API key format is s2_ + 32 hex chars (35 total), stored in ~/.hermes/.env as ABACUS_API_KEY
- s2_ keys get 200 on listProjects/listUseCases but 403 Invalid API Key on chat, deployments, agents, datasets, models, apiKeys, and org users
- A full-scope API key from the console API Keys Dashboard is required for conversation export
- Confirmed SDK action names: listProjects, listUseCases, listChatSessions (GET only), listDeployments, listDeploymentConversations, getDeploymentConversation, getChatSession, getChatResponse, listProjectsDashboard (POST only)
- Conversation export path: listDeployments?projectId=<pid> → listDeploymentConversations → getDeploymentConversation
- ChatLLM projects AI Vault (1503feb448) and chatllm-teams (14dbc716dc) are deployments

## Concepts
- Abacus.ai API
- API key authentication
- s2_ key scope
- REST API endpoints
- conversation export

## Files
- `references/abacus-ai.md`
- `/Users/davec/.hermes/skills/api-key-testing/references/abacus-ai.md`

_Importance: 4 · Confidence: 1_
