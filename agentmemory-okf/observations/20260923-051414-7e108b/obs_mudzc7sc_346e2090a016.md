---
type: discovery
title: System skills inventory retrieved via skills_list
description: post_tool_call hook showing available agent capabilities
resource: agentmemory://observation/obs_mudzc7sc_346e2090a016
tags: ["Cloudflare Workers", "Durable Objects", "Agents SDK", "Zero Trust / SASE", "Skill registry / capability discovery", "discovery"]
timestamp: 2026-09-23T10:48:16.999033+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 2
confidence: 1
---
# Summary

The skills_list tool was invoked with empty input and returned a success response containing an inventory of available agent skills. The list covers Cloudflare platform development, AI agents and Durable Objects, email services, Zero Trust/SASE, desktop automation, QA, 3D print recovery, and Hermes integration. The response was truncated, indicating additional skills exist beyond those shown.

## Facts
- skills_list returned success=true with a list of named skills
- Skills include agents-sdk (Cloudflare Workers AI agents, state management, RPC, Workflows, durable execution, queues, retries, observability, React hooks)
- Skills include cloudflare (Workers, Pages, KV, D1, R2, Workers AI, Vectorize, Agents SDK, Flagship, Tunnel, Spectrum, WAF, DDoS, Terraform, Pulumi)
- Skills include durable-objects (stateful coordination, RPC methods, SQLite storage, alarms, WebSockets, wrangler config, Vitest testing)
- Other skills: api-key-testing, cloudflare-email-service, cloudflare-one, cloudflare-one-migrations, computer-use, diy, dogfood, gcode-resume, hermes-multi-machine-sync, hermes-slash-command-dispatch
- Output was truncated after the hermes-slash-command-dispatch entry
- Multiple skills bias towards retrieval from Cloudflare docs over pre-trained knowledge

## Concepts
- Cloudflare Workers
- Durable Objects
- Agents SDK
- Zero Trust / SASE
- Skill registry / capability discovery

_Importance: 2 · Confidence: 1_
