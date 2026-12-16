---
type: Error
title: Skill 'himalaya' not found
description: Attempted to access non-existent skill via skill_view
resource: agentmemory://observation/obs_mtoyihsh_7e7170138c69
tags: ["skill discovery", "available_skills", "error"]
timestamp: 2026-09-05T22:30:55.887853+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_173045
importance: 2
confidence: 1
---
# Summary

The agent attempted to view the details of a skill named 'himalaya', but the request failed because the skill is not registered. This indicates a mismatch between the agent's internal knowledge/assumption and the actual environment capabilities.

## Facts
- The skill 'himalaya' does not exist in the current environment.
- Available skills include: agents-sdk, api-key-testing, cloudflare, computer-use, durable-objects, and others.
- The error suggests using 'skills_list' to view all available capabilities.

## Concepts
- skill discovery
- available_skills

_Importance: 2 · Confidence: 1_
