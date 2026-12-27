---
type: FileRead
title: Inspected Hermes AI profile config providers block
description: /Users/davec/.hermes/profiles/ai/config.yaml
resource: agentmemory://observation/obs_msal5u7w_2aad51b23a81
tags: ["Hermes profile config", "Apple FM provider", "local LLM server", "fileread"]
timestamp: 2026-08-01T16:28:41.603876+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 3
confidence: 1
---
# Summary

Read the providers section of the Hermes "ai" profile config to confirm its structure and active providers. The profile defaults to nous/tencent/hy3:free while routing system/compression tasks to a local Apple FM server, with additional kittentts and agentmemory integrations.

## Facts
- Config file exists at /Users/davec/.hermes/profiles/ai/config.yaml (5271 bytes)
- Default model is tencent/hy3:free with provider nous
- providers block includes apple-fm pointing at http://localhost:8001/v1, named "Apple FM"
- apple-fm is used for model system, compression (model system), with timeout 120
- Other providers referenced: kittentts, agentmemory; agentmemory wrapper at /Volumes/AI/Servers/agentmemory-kilo-hooks/agentmemory-wrapper.sh
- Working directory set to /Volumes/AI; threshold 0.5, enabled true
- Includes route and session-transfer slash commands plus mcp-router (npx)

## Concepts
- Hermes profile config
- Apple FM provider
- local LLM server

## Files
- `/Users/davec/.hermes/profiles/ai/config.yaml`

_Importance: 3 · Confidence: 1_
