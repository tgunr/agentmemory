---
type: Error
title: Skill lookup failure for apple-mcp
description: Attempted to view skill details for non-existent skill
resource: agentmemory://observation/obs_muevxlhh_c6245e7c6e37
tags: ["skill management", "MCP", "error"]
timestamp: 2026-09-24T02:00:42.244089+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260923_210032
importance: 2
confidence: 1
---
# Summary

The agent attempted to access the 'apple-mcp' skill, but it does not exist in the current environment. This error identifies a mismatch between expected and available skillsets.

## Facts
- Skill 'apple-mcp' was not found in the system.
- Available skills include: agents-sdk, api-key-testing, cloudflare, apple-mail, apple-notes, and others.
- The system suggests using skills_list to view all available skills.

## Concepts
- skill management
- MCP

_Importance: 2 · Confidence: 1_
