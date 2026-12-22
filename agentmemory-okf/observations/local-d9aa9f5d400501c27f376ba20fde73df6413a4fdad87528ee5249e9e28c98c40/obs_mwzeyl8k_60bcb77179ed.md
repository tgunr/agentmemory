---
type: discovery
title: Available AI skills inventory retrieved
description: skills_list tool call returned 20+ skills across categories
resource: agentmemory://observation/obs_mwzeyl8k_60bcb77179ed
tags: ["skills_list", "capability inventory", "AI skills/agents", "discovery"]
timestamp: 2026-11-27T20:08:09.476791+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 2
confidence: 1
---
# Summary

The skills_list tool was invoked and successfully returned an inventory of available AI skills with names, descriptions, and optional categories. This provides a capability map for the coding agent, highlighting Cloudflare-related skills (durable-objects, cloudflare-one-migrations, sandbox-migrate-to-next) alongside general utilities (diy, name-assistant) and Apple/macOS skills in the "apple" category.

## Facts
- Tool: skills_list; status: ok; duration_ms: 88; task_id: 9bd92e35-fba0-4db1-8055-79de2f142d28
- Skills include: api-key-testing, cloudflare-one-migrations, diy, durable-objects, dxf-colorize, gcode-resume, gcode-stacked-prints, hermes-multi-machine-sync, hermes-slash-command-dispatch, name-assistant, openwarp-providers, project-name-master, sandbox-migrate-to-next, slicer-automation, terminal-tool-selection, texas-landlord-tenant, z-diag-probe
- Apple-category skills: apple-mail, apple-notes, macos-computer-use
- durable-objects skill covers Workers integration, wrangler config, Vitest testing, RPC, SQLite storage, alarms, WebSockets
- cloudflare-one-migrations skill handles Zscaler ZIA/ZPA, Palo Alto, legacy VPN, SWG, SASE migrations to Cloudflare One

## Concepts
- skills_list
- capability inventory
- AI skills/agents

## Files
- `tool_output: skills_list result`

_Importance: 2 · Confidence: 1_
