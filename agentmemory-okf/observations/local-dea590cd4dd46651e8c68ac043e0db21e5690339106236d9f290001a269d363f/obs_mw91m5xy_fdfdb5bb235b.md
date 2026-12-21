---
type: CommandRun
title: skills_list returned available agent skills
description: Tool invocation with empty input returned a categorized skill inventory (output truncated)
resource: agentmemory://observation/obs_mw91m5xy_fdfdb5bb235b
tags: ["skills_list tool", "agent skill inventory", "Cloudflare Durable Objects", "commandrun"]
timestamp: 2026-11-09T09:12:34.194128+00:00
source: agentmemory
session_id: local-dea590cd4dd46651e8c68ac043e0db21e5690339106236d9f290001a269d363f
importance: 3
confidence: 1
---
# Summary

The skills_list tool was invoked with no arguments and returned a JSON list of available agent skills with names, descriptions, and categories. The result provides an inventory of capabilities ranging from Cloudflare infrastructure to 3D printing and macOS integrations, though the list was cut off mid-stream.

## Facts
- Tool: skills_list, input: {}, output: success true
- Skills returned include api-key-testing, cloudflare-one-migrations, durable-objects, gcode-resume, hermes-multi-machine-sync, sandbox-migrate-to-next, slicer-automation, texas-landlord-tenant, and others
- Apple-related skills (apple-mail, apple-notes, macos-computer-use, macos-integrations) have category "apple"; most others have category null
- durable-objects skill covers Workers integration, wrangler config, Vitest testing, and biases toward Cloudflare docs retrieval
- Output was truncated at agentmemory-hermes-integration entry

## Concepts
- skills_list tool
- agent skill inventory
- Cloudflare Durable Objects

_Importance: 3 · Confidence: 1_
