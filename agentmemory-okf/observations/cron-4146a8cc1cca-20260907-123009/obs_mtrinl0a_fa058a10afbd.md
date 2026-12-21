---
type: Observation
title: Skill lookup failed: himalaya not found
description: skill_view tool returned error for requested skill
resource: agentmemory://observation/obs_mtrinl0a_fa058a10afbd
tags: ["skill registry", "skill lookup", "skill not found", "observation"]
timestamp: 2026-09-07T17:30:18.009383+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_123009
importance: 2
confidence: 1
---
# Summary

The agent attempted to view a skill named "himalaya" using the skill_view tool, but the skill does not exist in the available skill catalog. The system returned an error listing 24 available skills and suggested using skills_list to discover them. This indicates a mismatch between the requested skill name and the actual skill registry.

## Facts
- Requested skill name: himalaya
- Error returned: Skill 'himalaya' not found
- 24 available skills listed including agents-sdk, cloudflare, computer-use, durable-objects, apple-mail, apple-notes, bettertouchtool
- Hint suggests using skills_list to see all available skills
- Hook: post_tool_call

## Concepts
- skill registry
- skill lookup
- skill not found

_Importance: 2 · Confidence: 1_
