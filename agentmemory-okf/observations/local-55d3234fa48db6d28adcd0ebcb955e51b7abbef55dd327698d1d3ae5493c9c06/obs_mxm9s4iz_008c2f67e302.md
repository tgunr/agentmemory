---
type: Error
title: Terminal command blocked by background review during skill lookup
description: post_tool_call hook returned is_error=true, status=blocked for tool_name=terminal
resource: agentmemory://observation/obs_mxm9s4iz_008c2f67e302
tags: ["terminal command blocking", "skill discovery", "cloudflare-dns skill", "background review allowlist", "error"]
timestamp: 2026-12-13T20:01:51.851208+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 4
confidence: 1
---
# Summary

A terminal command attempting to locate cloudflare-dns skill directories was blocked by a background review system. The environment restricts terminal access and permits only skill discovery/reading tools and skill management tools. The user should use skill_list, search_files, or read_file instead of terminal to find skill locations.

## Facts
- Tool "terminal" was denied by background review; only skill_view/skills_list/read_file/search_files for reading and skill_manage for changes are allowed
- Attempted command searched for cloudflare-dns skill directories under ~/.hermes/profiles and ~/.hermes/shared-skills
- Task ID: 070ce59b-03d7-446a-a8ef-6deab5a60122; Tool call ID: call-8e2a5e5e-d3cf-4e2d-ae7e-1af4268ba4ad

## Concepts
- terminal command blocking
- skill discovery
- cloudflare-dns skill
- background review allowlist

_Importance: 4 · Confidence: 1_
