---
type: CommandRun
title: Listed Abacus.ai deployments and conversations via API
description: Fetched 9 deployments for project 14dbc716dc and checked conversations per deployment
resource: agentmemory://observation/obs_mti80cnj_73fc7e1ad6cd
tags: ["Abacus.ai API", "deployment listing", "conversation listing", "shell scripting with curl and python", "commandrun"]
timestamp: 2026-09-01T05:22:22.340986+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

A shell script queried the Abacus.ai API to list all deployments for project chatllm-teams, then iterated over each deployment ID to fetch conversations. The output confirms 9 deployments exist, but only two contain conversation records, with the rest returning empty result arrays.

## Facts
- Command used curl with a redacted secret header against https://api.abacus.ai/api/v1/listDeployments?projectId=14dbc716dc
- 9 deployments returned and saved to /tmp/deps.json
- Deployments include ChatLLM Deployment (8c5cbe314), SearchLLM Deployment (93e37339e), ChatLLM Super Agent Deployment (9b6a28428), ChatLLM Audio Listener Deployment (89cf3e61c), ChatLLM Health Vertical Deployment (13a2d0c0a4), ChatLLM Media Deployment (bf3a90cb4), ChatLLM Role Play Vertical Deployment (53fed2940), ChatLLM Legal Vertical Deployment (13c2aaeb8e), ChatLLM Finance Vertical Deployment (1216f3bb32)
- Only 2 deployments have conversations: 8c5cbe314 (\"Exporting Data from Abacus.ai\") and 9b6a28428 (\"Helvetica Alternatives in Aspire\")
- Conversations endpoint: https://api.abacus.ai/api/v1/listDeploymentConversations?deploymentId=

## Concepts
- Abacus.ai API
- deployment listing
- conversation listing
- shell scripting with curl and python

## Files
- `/tmp/deps.json`

_Importance: 5 · Confidence: 1_
