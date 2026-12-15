---
type: Error
title: Skill lookup failed for 'himalaya'
description: Attempted to view details of a non-existent skill
resource: agentmemory://observation/obs_mtpo85ki_2415e9e95cbd
tags: ["skill discovery", "agent skills", "error"]
timestamp: 2026-09-06T10:30:43.504559+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_053030
importance: 2
confidence: 1
---
# Summary

The agent attempted to access the 'himalaya' skill via skill_view, but the skill was not found in the registry. This indicates a possible typo or a missing dependency that needs to be verified via skill listing.

## Facts
- The skill 'himalaya' does not exist in the current environment.
- Available skills include: agents-sdk, api-key-testing, cloudflare, computer-use, durable-objects, and others.
- System suggested using skills_list to discover available skills.

## Concepts
- skill discovery
- agent skills

_Importance: 2 · Confidence: 1_
