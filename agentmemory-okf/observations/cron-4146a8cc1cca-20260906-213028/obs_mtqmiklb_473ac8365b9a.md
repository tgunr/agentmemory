---
type: Error
title: Skill 'himalaya' not found in skill registry
description: skill_view call failed for requested skill name
resource: agentmemory://observation/obs_mtqmiklb_473ac8365b9a
tags: ["skill_view", "skill registry lookup failure", "skills_list", "email skill", "error"]
timestamp: 2026-09-07T02:30:36.478255+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_213028
importance: 2
confidence: 1
---
# Summary

The agent attempted to load a skill named "himalaya" (likely intended as an email/CLI skill) but no such skill exists in the registry. The returned available skills list shows email capability is instead covered by cloudflare-email-service and apple-mail, so the agent should use skills_list to find the correct skill or fall back to an available mail skill.

## Facts
- skill_view was called with name: "himalaya" and returned success: false
- Error message: "Skill 'himalaya' not found."
- Available skills returned: agents-sdk, api-key-testing, cloudflare, cloudflare-email-service, cloudflare-one, cloudflare-one-migrations, computer-use, diy, dogfood, durable-objects, gcode-resume, hermes-slash-command-dispatch, name-assistant, project-name-master, terminal-tool-selection, parked-mode, session-discipline, apple-mail, apple-notes, bettertouchtool
- Hint suggests using skills_list to see all available skills
- Email-related alternatives present: cloudflare-email-service, apple-mail

## Concepts
- skill_view
- skill registry lookup failure
- skills_list
- email skill

_Importance: 2 · Confidence: 1_
