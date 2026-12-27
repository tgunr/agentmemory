---
type: Search
title: List configuration skills via skills_list
description: skills_list filtered by category "configuration" returned 7 Hermes skills
resource: agentmemory://observation/obs_muolbn7v_73ae393022d0
tags: ["Hermes configuration", "skill management", "configuration layering", "secrets externalization", "search"]
timestamp: 2026-09-30T21:01:23.657484+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 2
confidence: 1
---
# Summary

The skills_list tool was invoked to enumerate all skills in the configuration category. It returned 7 skills related to Hermes configuration management, covering browser use integration, config layering, gateway control and platforms, secrets externalization, SSH terminal errors, and post-reboot checks. This discovery step establishes which procedural skills are available before invoking skill_view for details.

## Facts
- Tool skills_list was called with input {"category": "configuration"}
- Output success: true, count: 7, categories: ["configuration"]
- Skills returned: hermes-browser-use-key, hermes-config-layering, hermes-gateway-control, hermes-gateway-platforms, hermes-secrets, hermes-ssh-terminal, post-reboot-checklist
- Hint suggests using skill_view(name) to see full content, tags, and linked files

## Concepts
- Hermes configuration
- skill management
- configuration layering
- secrets externalization

## Files
- `skill_view(name)`

_Importance: 2 · Confidence: 1_
