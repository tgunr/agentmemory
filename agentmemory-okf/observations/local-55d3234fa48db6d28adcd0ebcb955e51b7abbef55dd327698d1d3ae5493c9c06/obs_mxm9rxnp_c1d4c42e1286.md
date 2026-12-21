---
type: Error
title: Failed skill_view for cloudflare-dns skill
description: Skill 'cloudflare-dns' not found; available skills listed in error response
resource: agentmemory://observation/obs_mxm9rxnp_c1d4c42e1286
tags: ["skill_view", "skill registry lookup", "skills_list", "Cloudflare DNS", "error"]
timestamp: 2026-12-13T20:01:42.949882+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 3
confidence: 1
---
# Summary

An attempt to load the 'cloudflare-dns' skill failed because that skill does not exist in the skill registry. The error response exposed the full list of available skills, none of which is named cloudflare-dns, so the caller should use skills_list or pick a relevant alternative. This matters because any DNS-related workflow must be mapped to an existing skill or handled without that skill.

## Facts
- tool_view call for skill 'cloudflare-dns' failed with success=false and error message "Skill 'cloudflare-dns' not found."
- available_skills includes: api-key-testing, cloudflare-one-migrations, diy, durable-objects, dxf-colorize, gcode-resume, gcode-stacked-prints, hermes-multi-machine-sync, jpeng-voip-manager, logging-management, name-assistant, openwarp-providers, project-name-master, raster-inlay-previews, sandbox-migrate-to-next, self-hosted-services, slicer-automation, terminal-tool-selection, texas-landlord-tenant, voipms-sms
- Hint in response: use skills_list to see all available skills
- Request context: turn_id local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06:070ce59b-03d7-446a-a8ef-6deab5a60122:015de1da, task_id 070ce59b-03d7-446a-a8ef-6deab5a60122
- Execution took 104 ms and status was error

## Concepts
- skill_view
- skill registry lookup
- skills_list
- Cloudflare DNS

_Importance: 3 · Confidence: 1_
