---
type: discovery
title: Listed 4 configuration skills via skills_list
description: Tool: skills_list with category=configuration
resource: agentmemory://observation/obs_mvwov2av_83638aded500
tags: ["skill registry", "configuration management", "config layering", "gateway control", "Hermes", "discovery"]
timestamp: 2026-10-31T17:42:20.259883+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 2
confidence: 1
---
# Summary

The skills_list tool was invoked with category "configuration" and returned four Hermes-related skills covering browser integration, configuration layering, gateway control via SIGUSR1, and post-reboot cwd verification. This establishes the available configuration skill set for operational and deployment tasks.

## Facts
- skills_list returned success=true with 4 skills in the configuration category
- hermes-browser-use-key: Wire Browser Use cloud browser in Hermes from Notes
- hermes-config-layering: Profile configs should overlay a global base, not fork it
- hermes-gateway-control: SIGUSR1 drain restart + adapter triage when gateway must restart from inside itself or an adapter shows down
- post-reboot-checklist: Run after a Hermes desktop/cli restart to verify TERMINAL_CWD leak and gateway cwd
- Hint: Use skill_view(name) to see full content, tags, and linked files

## Concepts
- skill registry
- configuration management
- config layering
- gateway control
- Hermes

_Importance: 2 · Confidence: 1_
