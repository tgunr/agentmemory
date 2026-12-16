---
type: Error
title: Skill view failed: invalid skill path
description: Attempted to view skill using absolute path
resource: agentmemory://observation/obs_mufoew0o_c8763e4034eb
tags: ["relative path vs absolute path", "skill discovery", "error"]
timestamp: 2026-09-24T15:17:58.290968+00:00
source: agentmemory
session_id: 20260924_101301_9370e6
importance: 2
confidence: 1
---
# Summary

An attempt was made to inspect the 'model-selection-routing' skill using an absolute file path. The operation failed because the skill tool requires a relative path identifier instead of a full system path.

## Facts
- The tool call to skill_view failed
- Input path provided was an absolute path: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing
- Error indicates skill names must be relative paths within the skills directory

## Concepts
- relative path vs absolute path
- skill discovery

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing`

_Importance: 2 · Confidence: 1_
