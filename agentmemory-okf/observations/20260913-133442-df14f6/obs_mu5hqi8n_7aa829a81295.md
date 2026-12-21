---
type: CommandRun
title: skills_list returned available agent capabilities
description: Tool invocation with empty category filter, output truncated
resource: agentmemory://observation/obs_mu5hqi8n_7aa829a81295
tags: ["skills_list", "agent capability discovery", "skill registry", "commandrun"]
timestamp: 2026-09-17T12:13:21.232554+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 2
confidence: 1
---
# Summary

The skills_list tool was invoked with an empty category filter and returned a success response containing a catalog of available agent skills. The output was truncated, but covers Cloudflare platform skills (Workers, Durable Objects, Email Service, Cloudflare One), utility skills (computer-use, gcode-resume, diy, dogfood), and integration skills (agentmemory-hermes-integration, api-key-testing). This discovery call establishes which capabilities are available to the agent.

## Facts
- Tool: skills_list with input category=""
- Output success: true, returned list of skills (truncated)
- Skills include agentmemory-hermes-integration, agents-sdk, api-key-testing, cloudflare, cloudflare-email-service, cloudflare-one, cloudflare-one-migrations, computer-use, diy, dogfood, durable-objects, gcode-resume, hermes-slash-command-dispatch
- agentmemory-hermes-integration note: native plugins must load AGENTMEMORY_SECRET from ~/.agentmemory/.env fallback to avoid 401 Unauthorized

## Concepts
- skills_list
- agent capability discovery
- skill registry

_Importance: 2 · Confidence: 1_
