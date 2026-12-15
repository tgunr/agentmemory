---
type: Error
title: Skill lookup failed for 'projects'
description: Attempted to use skill_view with invalid skill name
resource: agentmemory://observation/obs_mwvbojo6_71f08403d1a9
tags: ["skill discovery", "skill_view", "available skills", "error"]
timestamp: 2026-11-24T23:25:17.334352+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 2
confidence: 1
---
# Summary

The agent attempted to access a skill named 'projects' via skill_view, but the skill does not exist in the current environment. The operation failed and returned a list of valid available skills and a hint for discovery.

## Facts
- The tool call to skill_view with name 'projects' failed
- Error message: Skill 'projects' not found.
- Available skills include: agent-memory-infrastructure, cloudflare-one-migrations, durable-objects, hermes-multi-machine-sync, etc.
- System hint suggests using skills_list to view all available skills

## Concepts
- skill discovery
- skill_view
- available skills

_Importance: 2 · Confidence: 1_
