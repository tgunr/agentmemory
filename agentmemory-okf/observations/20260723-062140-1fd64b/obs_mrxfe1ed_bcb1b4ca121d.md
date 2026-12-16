---
type: Error
title: Permission denied for read_file tool
description: Attempt to read skill documentation failed
resource: agentmemory://observation/obs_mrxfe1ed_bcb1b4ca121d
tags: ["tool whitelisting", "access control", "security policy", "error"]
timestamp: 2026-07-23T11:26:06.225027+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 5
confidence: 1
---
# Summary

The agent attempted to read a skill documentation file using the standard read_file tool, but the operation was intercepted by a security policy. The system currently restricts background review processes to a specific whitelist of memory and skill-related tools.

## Facts
- Tool read_file was blocked by the background review process
- Error message: "Background review denied non-whitelisted tool: read_file. Only memory/skill tools are allowed."
- Target file: /Users/davec/.hermes/profiles/ai/skills/hermes-service-debugging/SKILL.md

## Concepts
- tool whitelisting
- access control
- security policy

## Files
- `/Users/davec/.hermes/profiles/ai/skills/hermes-service-debugging/SKILL.md`

_Importance: 5 · Confidence: 1_
