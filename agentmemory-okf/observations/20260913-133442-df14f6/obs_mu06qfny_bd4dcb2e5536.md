---
type: discovery
title: skills_list returned available agent skills
description: post_tool_call hook captured skills_list output
resource: agentmemory://observation/obs_mu06qfny_bd4dcb2e5536
tags: ["agent skills registry", "Cloudflare Workers Agents SDK", "Cloudflare Durable Objects", "AGENTMEMORY_SECRET env fallback", "discovery"]
timestamp: 2026-09-13T19:06:31.223665+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 3
confidence: 1
---
# Summary

The skills_list tool was invoked via post_tool_call and returned a catalog of available agent skills. The output describes capabilities ranging from Cloudflare infrastructure (Workers, Durable Objects, Email Service, Cloudflare One) to utility skills (computer-use, gcode-resume, api-key-testing). A notable security detail is the agentmemory-hermes-integration skill requiring AGENTMEMORY_SECRET fallback loading from ~/.agentmemory/.env to prevent 401 errors.

## Facts
- Tool skills_list returned success:true with a list of available skills (output truncated)
- Skills include: agentmemory-hermes-integration, agents-sdk, api-key-testing, cloudflare, cloudflare-email-service, cloudflare-one, cloudflare-one-migrations, computer-use, diy, dogfood, durable-objects, gcode-resume, hermes-slash-command-dispatch
- agentmemory-hermes-integration requires native plugins to load AGENTMEMORY_SECRET from ~/.agentmemory/.env as fallback to avoid 401 Unauthorized errors
- agents-sdk covers Cloudflare Workers Agents SDK: Agent class, state management, callable RPC, Workflows, durable execution, queues, retries, observability, React hooks
- cloudflare skill covers Workers, Pages, KV/D1/R2, Workers AI, Vectorize, Agents SDK, Flagship, Tunnel, Spectrum, WAF, DDoS, Terraform, Pulumi
- durable-objects covers Cloudflare Durable Objects: stateful coordination, RPC, SQLite storage, alarms, WebSockets, wrangler config, Vitest testing

## Concepts
- agent skills registry
- Cloudflare Workers Agents SDK
- Cloudflare Durable Objects
- AGENTMEMORY_SECRET env fallback

## Files
- `~/.agentmemory/.env`

_Importance: 3 · Confidence: 1_
