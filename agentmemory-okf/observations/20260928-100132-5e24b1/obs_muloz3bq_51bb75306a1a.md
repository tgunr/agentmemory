---
type: Error
title: skill_manage patch rejected for cad-pattern-classifier
description: Autonomous curation blocked on user-owned skill
resource: agentmemory://observation/obs_muloz3bq_51bb75306a1a
tags: ["skill management", "curator adoption", "user-owned skill protection", "error"]
timestamp: 2026-09-28T20:20:17.927388+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 5
confidence: 1
---
# Summary

A background curator attempted to patch the cad-pattern-classifier skill with expanded workflow, invariants, preview-labeler, and batch-pitfall guidance, but the operation was refused because the skill is user-owned (created_by='learn') and not opted into autonomous curation. To apply such patches, the skill must first be adopted via `hermes curator adopt cad-pattern-classifier`.

## Facts
- Tool skill_manage patch action targeted skill 'cad-pattern-classifier'.
- Patch failed: skill is not curator-managed (created_by='learn'); user-owned skills are off-limits to autonomous curation.
- Remedy provided: run `hermes curator adopt cad-pattern-classifier` to opt the skill into curation.
- Intended patch added expanded sections: When to use, Invariants, Workflow, Preview labeler workflow, Batch pitfalls.

## Concepts
- skill management
- curator adoption
- user-owned skill protection

_Importance: 5 · Confidence: 1_
