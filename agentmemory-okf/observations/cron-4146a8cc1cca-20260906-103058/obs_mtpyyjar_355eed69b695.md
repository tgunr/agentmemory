---
type: Error
title: Skill 'himalaya' not found
description: Attempted to access non-existent skill via skill_view
resource: agentmemory://observation/obs_mtpyyjar_355eed69b695
tags: ["skill management", "tool discovery", "error"]
timestamp: 2026-09-06T15:31:10.506339+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_103058
importance: 2
confidence: 1
---
# Summary

The agent attempted to view the details of a skill named 'himalaya' using the skill_view tool, but the operation failed because the skill is not registered. This identifies a mismatch between the agent's intent and the available skill set.

## Facts
- The skill 'himalaya' does not exist in the current environment.
- Available skills include: agents-sdk, cloudflare, computer-use, durable-objects, apple-mail, apple-notes, and others.
- The tool suggested using 'skills_list' to see all available skills.

## Concepts
- skill management
- tool discovery

_Importance: 2 · Confidence: 1_
