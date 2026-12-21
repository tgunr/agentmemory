---
type: Error
title: Skill 'vectoric-cam' not found via skill_view
description: post_tool_call hook output for skill_view
resource: agentmemory://observation/obs_mx9ipd60_ae626d6bf845
tags: ["skill registry", "skill_view", "tool error handling", "error"]
timestamp: 2026-12-04T21:50:39.336839+00:00
source: agentmemory
session_id: 20261204_155029_df98ae
importance: 2
confidence: 1
---
# Summary

The skill_view tool was invoked to view skill 'vectoric-cam', but the skill registry did not contain it. The response returned success: false with an error message and listed 20 available skills, hinting to use skills_list to see all available skills.

## Facts
- Tool skill_view called with name "vectoric-cam"
- Error returned: Skill 'vectoric-cam' not found (is_error: true, status: error)
- 20 available skills listed, including api-key-testing, cloudflare-one-migrations, durable-objects, slicer-automation, apple-mail, apple-notes
- task_id: sa-1-fa14f4a4, tool_call_id: call_0d70fced6aee47d280250058958dacee, duration_ms: 160

## Concepts
- skill registry
- skill_view
- tool error handling

_Importance: 2 · Confidence: 1_
