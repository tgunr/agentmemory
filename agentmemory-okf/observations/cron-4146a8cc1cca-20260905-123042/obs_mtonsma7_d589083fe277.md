---
type: Error
title: Skill lookup failed
description: Attempt to access 'himalaya' skill via skill_view
resource: agentmemory://observation/obs_mtonsma7_d589083fe277
tags: ["skill management", "capability discovery", "error"]
timestamp: 2026-09-05T17:30:52.494334+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_123042
importance: 2
confidence: 1
---
# Summary

The agent attempted to view details for a skill named 'himalaya', but the skill was not found. This indicates either a typo in the skill name or that the required capability is not installed.

## Facts
- Skill 'himalaya' does not exist in the current environment.
- Available skills include agents-sdk, cloudflare, computer-use, durable-objects, and others.
- Error message suggests using skills_list for full discovery.

## Concepts
- skill management
- capability discovery

_Importance: 2 · Confidence: 1_
