---
type: Error
title: skill_view failed: 'google-workspace' skill not found
description: Cron task attempted to load a non-existent skill
resource: agentmemory://observation/obs_mwurhwdp_b3c97997a920
tags: ["skill_view", "available skills", "cron task", "missing skill", "Google Workspace integration", "error"]
timestamp: 2026-11-24T14:00:14.893048+00:00
source: agentmemory
session_id: local-09d27c47d57cd6f403f5442e37959dad290f64bb3b42858ec91279078e371731
importance: 3
confidence: 1
---
# Summary

The cron task invoked skill_view for "google-workspace", but no such skill exists in the environment. The response returned the full list of available skills, revealing that Google Workspace functionality is not installed; an apple-mail skill would be the closest available email-related alternative.

## Facts
- Tool: skill_view, invoked with name "google-workspace"
- Error message: "Skill 'google-workspace' not found."
- Cron task ID: cron:a9b330e497a5:c433e138d39441ff96a83d7490492085
- Tool call ID: call_997aec9265fb44cc9d196ad7dd12c41f; duration 933 ms; status error
- Available skills: agent-memory-infrastructure, api-key-testing, apple-docs, cloudflare-one-migrations, diy, durable-objects, dxf-colorize, gcode-resume, gcode-stacked-prints, hermes-multi-machine-sync, hermes-slash-command-dispatch, name-assistant, openwarp-providers, project-name-master, sandbox-migrate-to-next, swiftui-macos, terminal-tool-selection, test-skill-2, text-to-image-free, apple-mail
- Error hint suggests using skills_list to enumerate all available skills

## Concepts
- skill_view
- available skills
- cron task
- missing skill
- Google Workspace integration

_Importance: 3 · Confidence: 1_
