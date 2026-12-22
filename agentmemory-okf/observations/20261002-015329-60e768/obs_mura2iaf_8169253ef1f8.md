---
type: Search
title: Available AI agent skills listed via skills_list
description: Post-tool-call observation of skill registry output
resource: agentmemory://observation/obs_mura2iaf_8169253ef1f8
tags: ["skill registry", "Cloudflare Agents SDK", "Cloudflare Durable Objects", "capability discovery", "search"]
timestamp: 2026-10-02T18:09:40.112419+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 2
confidence: 1
---
# Summary

The skills_list tool was invoked with empty input and returned a registry of available AI agent capabilities. The list includes several Cloudflare-focused skills for Workers, Durable Objects, Email Service, and Cloudflare One, alongside general utilities for computer use, 3D printing G-code, and Hermes state management. This establishes the available toolset for the coding agent's current session.

## Facts
- skills_list returned skills including Cloudflare capabilities: agents-sdk, cloudflare, cloudflare-email-service, cloudflare-one, cloudflare-one-migrations, durable-objects
- Other skills include api-key-testing, computer-use, diy, dxf-colorize, gcode-resume, gcode-stacked-prints, hermes-multi-machine-sync, hermes-slash-command-dispatch
- All Cloudflare skills bias towards retrieval from Cloudflare docs over pre-trained knowledge
- Output was truncated at hermes-slash-command-dispatch description

## Concepts
- skill registry
- Cloudflare Agents SDK
- Cloudflare Durable Objects
- capability discovery

_Importance: 2 · Confidence: 1_
