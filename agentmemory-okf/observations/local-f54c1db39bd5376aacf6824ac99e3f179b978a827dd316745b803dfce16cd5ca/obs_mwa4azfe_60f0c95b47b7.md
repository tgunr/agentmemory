---
type: CommandRun
title: skills_list returned 22+ available skills (truncated)
description: Empty-input query enumerating registered Hermes skills
resource: agentmemory://observation/obs_mwa4azfe_60f0c95b47b7
tags: ["skill registry", "Hermes agent capabilities", "tool discovery", "commandrun"]
timestamp: 2026-11-10T03:15:37.557078+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 2
confidence: 1
---
# Summary

The skills_list tool enumerated the Hermes agent's registered skills successfully. Output was truncated after agentmemory-hermes-integration, so the full skill set is larger than the 22 entries captured. This provides the available capability catalog for subsequent task routing.

## Facts
- Tool skills_list invoked with empty input returned success: true
- Skills listed include: api-key-testing, cloudflare-one-migrations, diy, durable-objects, dxf-colorize, gcode-resume, gcode-stacked-prints, hermes-multi-machine-sync, hermes-slash-command-dispatch, name-assistant, openwarp-providers, project-name-master, sandbox-migrate-to-next, slicer-automation, terminal-tool-selection, texas-landlord-tenant, z-diag-probe
- Apple-category skills: apple-mail, apple-notes, macos-computer-use, macos-integrations
- Last visible entry agentmemory-hermes-integration was truncated mid-description, indicating additional skills exist beyond the captured output
- Most skills have null category; apple-category skills are grouped under "apple"

## Concepts
- skill registry
- Hermes agent capabilities
- tool discovery

_Importance: 2 · Confidence: 1_
