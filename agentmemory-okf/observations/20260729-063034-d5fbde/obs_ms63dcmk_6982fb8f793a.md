---
type: Error
title: Tool Usage Denied
description: Attempted to use non-whitelisted patch tool
resource: agentmemory://observation/obs_ms63dcmk_6982fb8f793a
tags: ["tool whitelisting", "access control", "skill management", "error"]
timestamp: 2026-07-29T12:59:34.313650+00:00
source: agentmemory
session_id: 20260729_063034_d5fbde
importance: 5
confidence: 1
---
# Summary

The agent tried to update the documentation in a skill file using a `patch` command, but the execution was rejected because only memory and skill-specific tools are permitted in the current context.

## Facts
- The user attempted to use the `patch` tool on `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/SKILL.md`
- The operation was blocked by the system's security/policy constraints
- Error message: "Background review denied non-whitelisted tool: patch. Only memory/skill tools are allowed."

## Concepts
- tool whitelisting
- access control
- skill management

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/SKILL.md`

_Importance: 5 · Confidence: 1_
