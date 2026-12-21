---
type: Error
title: Skill delete refused: skill not curator-managed
description: Background curator cannot delete user-owned skill agentmemory-hermes-integration
resource: agentmemory://observation/obs_mtsw5qca_c13831488bc3
tags: ["skill curation", "curator ownership guard", "user-owned skills", "autonomous curation", "skill management", "error"]
timestamp: 2026-09-08T16:36:05.912686+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 5
confidence: 1
---
# Summary

The autonomous curator attempted to delete SKILL.md for the skill autonomous-ai-agents/agentmemory-hermes-integration, but the operation was rejected because the skill has no usage record and is therefore treated as user-owned. This shows the curation safety guard preventing autonomous deletion of user-owned skills; deletion requires explicit adoption via the hermes curator adopt command first.

## Facts
- Action attempted: delete on skill "autonomous-ai-agents/agentmemory-hermes-integration", file_path "SKILL.md"
- Result: success=false; refused by the background curator guard
- Reason: the skill is not curator-managed (no usage record); user-owned skills are off-limits to autonomous curation
- Remedy: run `hermes curator adopt autonomous-ai-agents/agentmemory-hermes-integration` to opt the skill in to curation

## Concepts
- skill curation
- curator ownership guard
- user-owned skills
- autonomous curation
- skill management

## Files
- `SKILL.md`
- `autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md`

_Importance: 5 · Confidence: 1_
