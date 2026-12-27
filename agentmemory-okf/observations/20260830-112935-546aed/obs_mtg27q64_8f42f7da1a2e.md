---
type: Error
title: Skill 'basic-memory' not found
description: Attempted to load the basic-memory skill via skill_view; it does not exist in the available skill set.
resource: agentmemory://observation/obs_mtg27q64_8f42f7da1a2e
tags: ["agent skills registry", "skill_view lookup failure", "skills_list discovery", "error"]
timestamp: 2026-08-30T17:04:36.409878+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 1
confidence: 1
---
# Summary

A skill_view call for 'basic-memory' failed because that skill is not registered. The response enumerated the skills that are actually available, so any plan relying on basic-memory must use a different skill or an alternative memory tool.

## Facts
- Requesting the skill named 'basic-memory' returned success: false with error "Skill 'basic-memory' not found."
- The skill hint advised using skills_list to see all available skills.
- Available skills include: agents-sdk, cloudflare, cloudflare-email-service, cloudflare-one, cloudflare-one-migrations, computer-use, diy, dogfood, durable-objects, gcode-resume, hermes-slash-command-dispatch, name-assistant, project-name-master, terminal-tool-selection, parked-mode, session-discipline, apple-notes, bettertouchtool, macos-computer-use, macos-integrations.

## Concepts
- agent skills registry
- skill_view lookup failure
- skills_list discovery

_Importance: 1 · Confidence: 1_
