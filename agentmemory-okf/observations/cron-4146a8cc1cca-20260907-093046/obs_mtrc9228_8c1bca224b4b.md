---
type: Error
title: Skill 'himalaya' not found; apple-mail is available instead
description: skill_view lookup for himalaya failed, returned list of available skills
resource: agentmemory://observation/obs_mtrc9228_8c1bca224b4b
tags: ["skill_view", "skills_list", "available skills inventory", "himalaya CLI email", "apple-mail skill", "error"]
timestamp: 2026-09-07T14:31:02.567241+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_093046
importance: 2
confidence: 1
---
# Summary

An attempt to view a skill named "himalaya" failed because no such skill exists in the environment. The error response enumerated available skills, revealing alternatives such as apple-mail and cloudflare-email-service for email work, and suggested using skills_list for the full catalog. Future requests should resolve the correct skill name before invoking skill_view.

## Facts
- skill_view was called with name "himalaya" and returned success: false with error "Skill 'himalaya' not found."
- Available skills listed: agents-sdk, api-key-testing, cloudflare, cloudflare-email-service, cloudflare-one, cloudflare-one-migrations, computer-use, diy, dogfood, durable-objects, gcode-resume, hermes-slash-command-dispatch, name-assistant, project-name-master, terminal-tool-selection, parked-mode, session-discipline, apple-mail, apple-notes, bettertouchtool
- Hint returned: "Use skills_list to see all available skills"
- The available list appears truncated/partial, so other skills may exist beyond those shown.
- For email-related tasking, "apple-mail" and "cloudflare-email-service" are the available alternatives.

## Concepts
- skill_view
- skills_list
- available skills inventory
- himalaya CLI email
- apple-mail skill

_Importance: 2 · Confidence: 1_
