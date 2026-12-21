---
type: discovery
title: skills_list returned available agent skills
description: post_tool_call hook for skills_list tool
resource: agentmemory://observation/obs_munxkmxn_bfcb996e64e9
tags: ["skills_list", "Cloudflare Workers", "Durable Objects", "AI agents", "skill discovery", "discovery"]
timestamp: 2026-09-30T09:56:32.408928+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 2
confidence: 1
---
# Summary

The skills_list tool was invoked to discover available agent capabilities. It returned a list of 13+ skills spanning Cloudflare development (Workers, Durable Objects, Agents SDK, Email Service, Cloudflare One), desktop automation (computer-use), 3D printing (gcode-resume), and internal tooling (hermes). This establishes the skill inventory available to the coding agent for task routing.

## Facts
- Tool skills_list was called with empty input {}
- Returned success: true with a list of skills including agents-sdk, api-key-testing, cloudflare, cloudflare-email-service, cloudflare-one, cloudflare-one-migrations, computer-use, diy, durable-objects, dxf-colorize, gcode-resume, hermes-multi-machine-sync, hermes-slash-command-dispatch
- agents-sdk covers Agent class, state management, callable RPC, Workflows, durable execution, queues, retries, observability, and React hooks
- durable-objects covers Workers integration, wrangler config, Vitest testing, SQLite storage, alarms, WebSockets, RPC methods
- cloudflare-email-service covers Email Sending + Email Routing, SPF/DKIM/DMARC, wrangler email setup, MCP email tools
- computer-use enables background desktop driving (clicking, typing, scrolling, dragging) across macOS, Windows, Linux
- Output was truncated after hermes-slash-command-dispatch

## Concepts
- skills_list
- Cloudflare Workers
- Durable Objects
- AI agents
- skill discovery

## Files
- `skills_list tool output`

_Importance: 2 · Confidence: 1_
