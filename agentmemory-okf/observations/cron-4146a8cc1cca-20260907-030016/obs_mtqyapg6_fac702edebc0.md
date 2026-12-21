---
type: Error
title: Skill "himalaya" not found in available skills
description: skill_view lookup failed; list of available skills returned
resource: agentmemory://observation/obs_mtqyapg6_fac702edebc0
tags: ["skill_view", "skill lookup failure", "available skills", "himalaya email CLI", "error"]
timestamp: 2026-09-07T08:00:24.917061+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_030016
importance: 3
confidence: 1
---
# Summary

The agent attempted to load a skill named "himalaya" via skill_view, but the skill does not exist in the environment. The returned list of available skills shows email-adjacent alternatives (apple-mail, cloudflare-email-service) plus other tooling skills. This indicates any email/CLI workflow relying on himalaya must be replaced or the correct skill name discovered with skills_list.

## Facts
- skill_view called with name "himalaya" returned success=false
- Error: Skill 'himalaya' not found
- Available skills include: agents-sdk, api-key-testing, cloudflare, cloudflare-email-service, cloudflare-one, cloudflare-one-migrations, computer-use, diy, dogfood, durable-objects, gcode-resume, hermes-slash-command-dispatch, name-assistant, project-name-master, terminal-tool-selection, parked-mode, session-discipline, apple-mail, apple-notes, bettertouchtool
- Hint: use skills_list to see all available skills
- No email CLI skill named "himalaya" exists; email-related skills available are "apple-mail" and "cloudflare-email-service"

## Concepts
- skill_view
- skill lookup failure
- available skills
- himalaya email CLI

_Importance: 3 · Confidence: 1_
