---
type: Error
title: Skill 'himalaya' not found during skill_view lookup
description: post_tool_call hook returned error for missing skill
resource: agentmemory://observation/obs_mxw8qb49_ac3bb04d7059
tags: ["skill registry lookup", "missing skill error", "error"]
timestamp: 2026-12-20T19:30:09.225825+00:00
source: agentmemory
session_id: local-53a11f686eaf6c86c549c8d1e6482f2948e96f9694432f48f3446d2f14aa0212
importance: 2
confidence: 1
---
# Summary

A skill_view call requested the 'himalaya' skill, but the skill registry does not contain it. The call returned an error with a list of 20 available alternative skills and a hint to use skills_list for enumeration.

## Facts
- Tool name: skill_view
- Requested skill name: himalaya
- Error message: Skill 'himalaya' not found.
- is_error: true, status: error, duration_ms: 64
- Task ID: cron:4146a8cc1cca:b31d079ce3a041ecb876d56218d2bfe7
- 20 available skills listed, including diy, durable-objects, logging-management, self-hosted-services, terminal-tool-selection
- Hint suggests using skills_list to see all available skills

## Concepts
- skill registry lookup
- missing skill error

_Importance: 2 · Confidence: 1_
