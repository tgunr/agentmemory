---
type: CommandRun
title: Listed Abacus.ai deployments for AI Vault and chatllm-teams
description: Terminal curl calls to listDeployments API endpoint
resource: agentmemory://observation/obs_mti8005d_9d0a1f15a5ba
tags: ["Abacus.ai API", "model deployment", "OpenAI GPT-4 128K Latest", "commandrun"]
timestamp: 2026-09-01T05:22:06.082336+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 4
confidence: 1
---
# Summary

A terminal command queried the Abacus.ai listDeployments API for two projects. AI Vault had no deployments, while chatllm-teams had three active GPT-4 128K deployments in us-west-2. This reveals the current model serving infrastructure state for both projects.

## Facts
- AI Vault project (1503feb448) returned an empty result array
- chatllm-teams project (14dbc716dc) returned three ACTIVE deployments: ChatLLM Deployment, SearchLLM Deployment, and ChatLLM Super Agent Deployment
- All chatllm-teams deployments use OpenAI GPT-4 128K Latest (modelId 10e252dfa8), region us-west-2, callsPerSecond 5, created 2025-08-19
- API key secret in variable K was redacted before execution

## Concepts
- Abacus.ai API
- model deployment
- OpenAI GPT-4 128K Latest

_Importance: 4 · Confidence: 1_
