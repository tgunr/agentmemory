---
type: Observation
title: Skill lookup failed: himalaya not found
description: Post-tool skill_view attempt to load the himalaya skill
resource: agentmemory://observation/obs_mtpwt6ce_74bc0f8962a4
tags: ["skill discovery", "skill_view", "skills_list", "AI agent skills", "observation"]
timestamp: 2026-09-06T14:31:01.211495+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_093053
importance: 1
confidence: 1
---
# Summary

A request to view the himalaya skill failed because that skill is not installed. The tool returned the available skill list and a hint to use skills_list for discovery.

## Facts
- skill_view for name 'himalaya' returned success: false with error: Skill 'himalaya' not found.
- Available skills include: agents-sdk, api-key-testing, cloudflare, cloudflare-email-service, cloudflare-one, cloudflare-one-migrations, computer-use, diy, dogfood, durable-objects, gcode-resume, hermes-slash-command-dispatch, name-assistant, project-name-master, terminal-tool-selection, parked-mode, session-discipline, apple-mail, apple-notes, bettertouchtool.
- The response hint says to use skills_list to see all available skills.

## Concepts
- skill discovery
- skill_view
- skills_list
- AI agent skills

_Importance: 1 · Confidence: 1_
