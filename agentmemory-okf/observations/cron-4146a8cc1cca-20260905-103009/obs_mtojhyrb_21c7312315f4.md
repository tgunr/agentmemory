---
type: Error
title: Skill lookup failed for 'himalaya'
description: Attempted to use skill_view on non-existent skill
resource: agentmemory://observation/obs_mtojhyrb_21c7312315f4
tags: ["skill management", "tool discovery", "error"]
timestamp: 2026-09-05T15:30:36.980196+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_103009
importance: 2
confidence: 1
---
# Summary

The user attempted to view details for the 'himalaya' skill, but the tool returned an error indicating the skill is not installed. This failure prevents further tool execution related to that specific skill.

## Facts
- Skill 'himalaya' does not exist in the current environment
- Available skills include agents-sdk, cloudflare, computer-use, and durable-objects among others
- System suggests using skills_list for complete discovery

## Concepts
- skill management
- tool discovery

_Importance: 2 · Confidence: 1_
