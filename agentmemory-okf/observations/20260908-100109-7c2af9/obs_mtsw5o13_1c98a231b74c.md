---
type: Error
title: Curator delete refused: skill not curator-managed
description: Automatic curation blocked for user-owned skill
resource: agentmemory://observation/obs_mtsw5o13_1c98a231b74c
tags: ["skill_manage", "hermes curator", "autonomous curation", "user-owned skill protection", "skill adoption", "error"]
timestamp: 2026-09-08T16:36:02.917111+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 5
confidence: 1
---
# Summary

The skill_manage tool attempted an automated deletion of the skill autonomous-ai-agents/agentmemory-hermes-integration, but the background curator refused because the skill lacks a usage record and is therefore treated as user-owned. To permit future automated curation, the skill must be explicitly adopted via the hermes curator adopt command.

## Facts
- Tool: skill_manage; hook: post_tool_call
- Action attempted: delete of skill named autonomous-ai-agents/agentmemory-hermes-integration
- Result: success=false
- Error: background curator refused delete because the skill is not curator-managed (no usage record)
- User-owned skills are off-limits to autonomous curation
- Remedy: run `hermes curator adopt autonomous-ai-agents/agentmemory-hermes-integration` to opt it in

## Concepts
- skill_manage
- hermes curator
- autonomous curation
- user-owned skill protection
- skill adoption

## Files
- `autonomous-ai-agents/agentmemory-hermes-integration`

_Importance: 5 · Confidence: 1_
