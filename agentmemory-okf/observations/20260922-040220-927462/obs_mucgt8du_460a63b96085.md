---
type: CommandRun
title: skills_list returns empty for hermes-agent category
description: Tool query with category filter hermes-agent
resource: agentmemory://observation/obs_mucgt8du_460a63b96085
tags: ["skills_list", "hermes-agent", "skill registry", "commandrun"]
timestamp: 2026-09-22T09:21:51.971241+00:00
source: agentmemory
session_id: 20260922_040220_927462
importance: 2
confidence: 1
---
# Summary

The skills_list tool was invoked to enumerate skills in the hermes-agent category, but returned an empty result set with zero skills and zero categories. This indicates the category is currently unpopulated or no skills are registered under it, and the system points callers to skill_view(name) for detailed inspection of individual skills.

## Facts
- Tool called: skills_list with input category "hermes-agent"
- Output: success true, skills [], categories [], count 0
- Hint suggests using skill_view(name) to see full content, tags, and linked files

## Concepts
- skills_list
- hermes-agent
- skill registry

_Importance: 2 · Confidence: 1_
