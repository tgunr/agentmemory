---
type: CommandRun
title: skills_list returned available agent skills
description: Tool returned a list of installed skills with names and descriptions; output was truncated
resource: agentmemory://observation/obs_mu5j8joh_c0131050be86
tags: ["skills_list", "agent skills registry", "Cloudflare Workers", "Durable Objects", "AGENTMEMORY_SECRET fallback", "桌面自动化", "desktop automation", "commandrun"]
timestamp: 2026-09-17T12:55:22.526721+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 2
confidence: 1
---
# Summary

The skills_list tool was invoked with no input and returned a JSON array of available skills with names and descriptions. The response covered Cloudflare-related skills (Workers, Durable Objects, Email Service, One), agent memory integration, API key testing, desktop automation, DIY, QA, 3D printing, and Hermes slash commands. The output was truncated, so the full skill list is not visible.

## Facts
- Tool: skills_list with empty input {} returned success: true
- Skills listed include agentmemory-hermes-integration, agents-sdk, api-key-testing, cloudflare, cloudflare-email-service, cloudflare-one, cloudflare-one-migrations, computer-use, diy, dogfood, durable-objects, gcode-resume, hermes-slash-command-dispatch
- agentmemory-hermes-integration requires native plugins to load AGENTMEMORY_SECRET from ~/.agentmemory/.env as fallback to avoid 401 Unauthorized
- Output was truncated after hermes-slash-command-dispatch description
- Multiple skills bias towards retrieval from Cloudflare docs over pre-trained knowledge

## Concepts
- skills_list
- agent skills registry
- Cloudflare Workers
- Durable Objects
- AGENTMEMORY_SECRET fallback
- 桌面自动化
- desktop automation

## Files
- `~/.agentmemory/.env`

_Importance: 2 · Confidence: 1_
