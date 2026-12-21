---
type: discovery
title: Skill catalog listing available agent skills
description: skills_list call returned the full available skill set for the agent environment
resource: agentmemory://observation/obs_muqogjep_87b39de60ac7
tags: ["skills_list", "skill catalog", "Cloudflare Agents SDK", "Cloudflare Durable Objects", "Cloudflare Email Service", "Cloudflare One Zero Trust", "computer use automation", "Hermes tooling", "discovery"]
timestamp: 2026-10-02T08:04:43.197983+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 2
confidence: 1
---
# Summary

The agent queried the available skills catalog to determine which specialized guidance to load for the task. The catalog is heavily weighted toward Cloudflare platform development, plus desktop automation, 3D printing utilities, and Hermes tooling, so relevant skills can be selected based on the task domain.

## Facts
- skills_list returned success true with a skills array of available skills
- Cloudflare-related skills include agents-sdk, cloudflare, cloudflare-email-service, cloudflare-one, cloudflare-one-migrations, and durable-objects
- agents-sdk covers Workers Agents SDK stateful agents, RPC, Workflows, durable execution, queues, and React hooks
- durable-objects covers Durable Objects RPC, SQLite storage, alarms, WebSockets, Workers integration, wrangler config, and Vitest testing
- Other skills include api-key-testing, computer-use, diy, dxf-colorize, gcode-resume, gcode-stacked-prints, hermes-multi-machine-sync, and hermes-slash-command-dispatch
- The skill list was truncated after hermes-slash-command-dispatch, so additional skills may exist

## Concepts
- skills_list
- skill catalog
- Cloudflare Agents SDK
- Cloudflare Durable Objects
- Cloudflare Email Service
- Cloudflare One Zero Trust
- computer use automation
- Hermes tooling

_Importance: 2 · Confidence: 1_
