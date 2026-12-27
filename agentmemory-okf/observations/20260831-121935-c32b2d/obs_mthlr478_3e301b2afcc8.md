---
type: Error
title: skill_view failed: session-consolidation not found
description: post_tool_call hook result for tool skill_view
resource: agentmemory://observation/obs_mthlr478_3e301b2afcc8
tags: ["skill lookup", "skill registry", "skill_view", "error"]
timestamp: 2026-08-31T18:59:19.937573+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 2
confidence: 1
---
# Summary

The skill_view tool was invoked to look up a skill named "session-consolidation", but that skill is not registered. The system returned an error along with a list of 20 available skills and suggested using skills_list to enumerate them. The requested skill name was likely incorrect or the skill is not installed.

## Facts
- Tool skill_view was called with name "session-consolidation"
- Response: success=false, error="Skill 'session-consolidation' not found."
- 20 available skills returned, including session-discipline, computer-use, durable-objects, cloudflare, and agents-sdk
- Hint suggests using skills_list to see all available skills

## Concepts
- skill lookup
- skill registry
- skill_view

_Importance: 2 · Confidence: 1_
