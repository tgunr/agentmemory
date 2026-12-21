---
type: Search
title: Skill 'himalaya' not found in available skills
description: Attempted skill_view for 'himalaya' and got a not-found error listing available skills
resource: agentmemory://observation/obs_mts31avt_dd06b6c5ae76
tags: ["skill lookup / skill discovery", "skill_view not found error", "skills_list", "search"]
timestamp: 2026-09-08T03:00:50.391506+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_220042
importance: 1
confidence: 1
---
# Summary

An attempt to load the 'himalaya' skill failed because that skill is not registered in the current environment. The error response exposed the full list of available skills and suggested using skills_list for discovery. This matters because any workflow requiring the himalaya skill must be re-planned using an alternative available skill.

## Facts
- skill_view for name 'himalaya' returned success: false with error "Skill 'himalaya' not found."
- The response included a hint to use skills_list to see all available skills.
- Available skills include agents-sdk, api-key-testing, cloudflare, cloudflare-email-service, cloudflare-one, cloudflare-one-migrations, computer-use, diy, dogfood, durable-objects, gcode-resume, hermes-slash-command-dispatch, name-assistant, project-name-master, terminal-tool-selection, parked-mode, session-discipline, apple-mail, apple-notes, bettertouchtool.

## Concepts
- skill lookup / skill discovery
- skill_view not found error
- skills_list

_Importance: 1 · Confidence: 1_
