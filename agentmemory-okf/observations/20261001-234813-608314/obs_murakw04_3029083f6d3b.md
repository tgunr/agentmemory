---
type: CommandRun
title: skills_list returned available agent skills
description: Tool call to skills_list with empty input returned success and a list of skills
resource: agentmemory://observation/obs_murakw04_3029083f6d3b
tags: ["skills_list", "available agent skills", "Cloudflare skills", "能力列表", "commandrun"]
timestamp: 2026-10-02T18:23:57.695732+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 2
confidence: 1
---
# Summary

The skills_list tool was invoked with no parameters and returned a successful response containing an array of available skills with names and descriptions. All skills had null categories. The output was truncated mid-list, so additional skills beyond openwarp-providers were not visible. This provides an inventory of capabilities available to the coding agent.

## Facts
- Tool: skills_list, Input: {}, Output success: true
- Skills returned include: agents-sdk, api-key-testing, cloudflare, cloudflare-email-service, cloudflare-one, cloudflare-one-migrations, diy, durable-objects, dxf-colorize, gcode-resume, gcode-stacked-prints, hermes-multi-machine-sync, hermes-slash-command-dispatch, name-assistant, openwarp-providers
- All listed skills have category: null
- Output was truncated after openwarp-providers skill
- agents-sdk skill covers Cloudflare Workers Agents SDK: state management, RPC, Workflows, queues, retries, observability, React hooks
- cloudflare skill covers Workers, Pages, storage (KV/D1/R2), AI, Flagship, Tunnel, Spectrum, WAF, DDoS, Terraform, Pulumi

## Concepts
- skills_list
- available agent skills
- Cloudflare skills
- 能力列表

_Importance: 2 · Confidence: 1_
