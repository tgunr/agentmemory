---
type: CommandRun
title: Listed available agent skills via skills_list
description: post_tool_call hook returned skill registry with ~20+ skills
resource: agentmemory://observation/obs_mx90obnr_9e4f036e3c5a
tags: ["skills_list", "skill registry", "capability discovery", "commandrun"]
timestamp: 2026-12-04T13:25:57.639715+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 2
confidence: 1
---
# Summary

A skills_list tool call returned the agent's available capability registry. The response included roughly 20 visible skills spanning Cloudflare (durable-objects, cloudflare-one-migrations, sandbox-migrate-to-next), 3D printing (gcode-resume, gcode-stacked-prints, slicer-automation), Apple ecosystem (apple-mail, apple-notes, macos-computer-use), and miscat tools. The output was truncated, so the full inventory is not captured.

## Facts
- Tool name: skills_list
- Status: ok, duration_ms: 55, is_error: false
- Task ID: be5b6c86-6704-40f1-9daf-58c95f135574
- Tool call ID: call_6e154d6dda2f34efec1bc6e1
- Output success: true
- Visible skills include: api-key-testing, cloudflare-one-migrations, diy, durable-objects, dxf-colorize, gcode-resume, gcode-stacked-prints, hermes-multi-machine-sync, hermes-slash-command-dispatch, name-assistant, openwarp-providers, project-name-master, sandbox-migrate-to-next, slicer-automation, terminal-tool-selection, texas-landlord-tenant, z-diag-probe, apple-mail, apple-notes, macos-computer-use
- Output was truncated mid-list
- Some skills have category tags (e.g., apple-mail and apple-notes are category "apple")

## Concepts
- skills_list
- skill registry
- capability discovery

_Importance: 2 · Confidence: 1_
