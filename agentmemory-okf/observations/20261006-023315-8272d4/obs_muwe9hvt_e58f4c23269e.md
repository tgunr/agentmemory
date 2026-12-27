---
type: CommandRun
title: List available AI assistant skills via skills_list tool
description: Tool returned dozens of skill definitions, output truncated
resource: agentmemory://observation/obs_muwe9hvt_e58f4c23269e
tags: ["skills_list", "AI skill inventory", "Cloudflare Workers Durable Objects", "macOS integrations", "commandrun"]
timestamp: 2026-10-06T08:05:55.525973+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 2
confidence: 1
---
# Summary

The skills_list tool was called to enumerate the AI assistant's available skills. It returned a large inventory spanning Cloudflare development, macOS automation, 3D printing/slicer tools, API testing, and domain-specific assistants like Texas landlord-tenant and OpenWarp providers. The output was truncated, indicating more skills exist beyond those shown.

## Facts
- skills_list tool invoked with empty input and returned success: true
- Returned skills include api-key-testing, cloudflare-one-migrations, diy, durable-objects, dxf-colorize, gcode-resume, gcode-stacked-prints, hermes-multi-machine-sync, hermes-slash-command-dispatch, name-assistant, openwarp-providers, project-name-master, sandbox-migrate-to-next, slicer-automation, terminal-tool-selection, texas-landlord-tenant
- Apple-category skills include apple-mail, apple-notes, bettertouchtool, macos-computer-use, macos-integrations
- durable-objects skill covers Workers integration, wrangler config, SQLite storage, alarms, WebSockets, and Vitest testing
- cloudflare-one-migrations skill handles Zscaler ZIA/ZPA, Palo Alto, legacy VPN, SWG, or SASE stack migrations to Cloudflare One
- Output was truncated after macos-integrations entry

## Concepts
- skills_list
- AI skill inventory
- Cloudflare Workers Durable Objects
- macOS integrations

_Importance: 2 · Confidence: 1_
