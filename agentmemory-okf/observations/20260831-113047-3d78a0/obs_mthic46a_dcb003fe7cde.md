---
type: file_write
title: Abacus.ai API notes saved to api-key-testing skill
description: Verified endpoint, auth, key-scope, and conversation-export notes
resource: agentmemory://observation/obs_mthic46a_dcb003fe7cde
tags: ["Abacus.ai API", "apiKey header authentication", "s2 API key scoping", "Python SDK endpoint names", "deployment conversation export", "skill reference documentation", "file_write"]
timestamp: 2026-08-31T17:23:41.216049+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 6
confidence: 1
---
# Summary

The agent saved verified Abacus.ai API notes into the api-key-testing skill reference after testing endpoint and key-scope behavior. The notes establish that s2_ keys only access catalog endpoints and block conversation export, so a full-scope console key is needed.

## Facts
- Wrote reference file to skill api-key-testing at /Users/davec/.hermes/skills/api-key-testing/references/abacus-ai.md; tool returned success true.
- Abacus.ai API base is https://api.abacus.ai/api/v1/; using /v1/ directly on api.abacus.ai 404s with marketing HTML.
- Auth uses apiKey header in Abacus official style; Bearer returns the same Invalid API Key shape and is not correct.
- EU endpoint api.eu.abacus.ai does not resolve (000); US only as of 2026-08-31.
- API key format is s2_ plus 32 hex chars for 35 total; stored in ~/.hermes/.env as ABACUS_API_KEY and in Notes AI/API Keys.
- With s2_ keys, listProjects and listUseCases work via GET with no params; listChatSessions is GET-only but returns 403 Invalid API Key and is scoped out.
- SDK-listed deployment and chat endpoints listDeployments, listDeploymentConversations, getDeploymentConversation, getChatSession, and getChatResponse exist but return 403 with s2_ keys; listProjectsDashboard is POST-only and also 403 with s2_ keys.
- ChatLLM projects AI Vault 1503feb448 and chatllm-teams 14dbc716dc are deployments; export path is listDeployments with projectId then listDeploymentConversations then getDeploymentConversation; listChatSessions is only for DS Co-pilot.
- s2_ keys authenticate with narrow scope: 200 on listProjects and listUseCases, 403 Invalid API Key on chat, deployments, agents, datasets, models, apiKeys, and org users; a full-scope console API Keys Dashboard key is required for conversation export.

## Concepts
- Abacus.ai API
- apiKey header authentication
- s2 API key scoping
- Python SDK endpoint names
- deployment conversation export
- skill reference documentation

## Files
- `/Users/davec/.hermes/skills/api-key-testing/references/abacus-ai.md`
- `references/abacus-ai.md`

_Importance: 6 · Confidence: 1_
