---
type: discovery
title: skills_list returned available agent skills inventory
description: post_tool_call hook captured the full skills catalog response
resource: agentmemory://observation/obs_muwqz2vh_66cb7434d261
tags: ["skills inventory / capability discovery", "MCP skills catalog", "Cloudflare Durable Objects", "G-code 3D printing", "macOS integrations", "discovery"]
timestamp: 2026-10-06T14:01:44.520328+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 2
confidence: 1
---
# Summary

The skills_list tool was invoked with no input and returned a catalog of available agent skills, each with a name, description, and optional category. This discovery reveals the agent's current capability surface, including Cloudflare Workers/Durable Objects support, 3D printing G-code utilities, macOS automation, and project naming assistance. The truncated output suggests additional skills exist beyond those shown.

## Facts
- skills_list tool returned success: true with a list of skills
- Skills include api-key-testing, cloudflare-one-migrations, diy, durable-objects, dxf-colorize, gcode-resume, gcode-stacked-prints
- Skills include hermes-multi-machine-sync, hermes-slash-command-dispatch, name-assistant, openwarp-providers, project-name-master
- Skills include sandbox-migrate-to-next, slicer-automation, terminal-tool-selection, texas-landlord-tenant
- Apple-category skills include apple-mail, apple-notes, bettertouchtool, macos-computer-use, macos-integrations
- Output was truncated with [...] indicating more skills exist beyond the visible list

## Concepts
- skills inventory / capability discovery
- MCP skills catalog
- Cloudflare Durable Objects
- G-code 3D printing
- macOS integrations

## Files
- `skills_list tool output`

_Importance: 2 · Confidence: 1_
