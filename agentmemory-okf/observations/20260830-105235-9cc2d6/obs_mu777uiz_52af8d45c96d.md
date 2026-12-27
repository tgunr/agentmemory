---
type: Error
title: skill_view lookup failed: session-discipline not found
description: Requested skill does not exist; 20 alternative skills listed
resource: agentmemory://observation/obs_mu777uiz_52af8d45c96d
tags: ["skill_view", "skill lookup", "skill registry", "error"]
timestamp: 2026-09-18T16:54:26.888772+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

A skill_view call for 'session-discipline' returned failure because the skill is not registered. The response enumerated 20 available skills and advised using skills_list for discovery. No files or secrets were involved.

## Facts
- Skill 'session-discipline' was not found
- Available skills include agents-sdk, api-key-testing, cloudflare, cloudflare-email-service, cloudflare-one, cloudflare-one-migrations, computer-use, diy, dogfood, durable-objects, gcode-resume, hermes-multi-machine-sync, hermes-slash-command-dispatch, name-assistant, project-name-master, terminal-tool-selection, texas-landlord-tenant, apple-mail, apple-notes, bettertouchtool
- Hint: Use skills_list to see all available skills

## Concepts
- skill_view
- skill lookup
- skill registry

_Importance: 3 · Confidence: 1_
