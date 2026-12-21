---
type: Error
title: Skill creation rejected: missing YAML frontmatter
description: skill_manage create agentmemory-hermes-integration (mcp)
resource: agentmemory://observation/obs_mtsvnfgs_9bee593af4aa
tags: ["skill management", "YAML frontmatter", "SKILL.md validation", "Hermes AgentMemory integration", "mcp skill category", "error"]
timestamp: 2026-09-08T16:21:51.999850+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 5
confidence: 1
---
# Summary

A skill_manage create operation for the 'agentmemory-hermes-integration' skill was rejected because the SKILL.md content did not begin with valid YAML frontmatter delimiters. The entire batch was rolled back, so no changes were persisted. The skill was meant to document Hermes AgentMemory integration including session registration, 404 recovery, OKF index creation, and memory consolidation commands.

## Facts
- Skill creation for 'agentmemory-hermes-integration' in category 'mcp' failed
- Error: SKILL.md must start with YAML frontmatter (---). See existing skills for format.
- Batch aborted; all touched skills rolled back. Failed index: 0, completed before failure: 0
- Intended skill covers AgentMemory 404 recovery, OKF index creation, session transfer, and memory consolidation via Hermes CLI

## Concepts
- skill management
- YAML frontmatter
- SKILL.md validation
- Hermes AgentMemory integration
- mcp skill category

## Files
- `SKILL.md`

_Importance: 5 · Confidence: 1_
