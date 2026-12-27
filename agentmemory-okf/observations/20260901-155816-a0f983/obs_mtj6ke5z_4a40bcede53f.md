---
type: Error
title: Skill patch refused: session-consolidation not curator-managed
description: skill_manage patch action blocked by curator ownership policy
resource: agentmemory://observation/obs_mtj6ke5z_4a40bcede53f
tags: ["skill curation", "curator-managed skills", "session consolidation pipeline", "error"]
timestamp: 2026-09-01T21:29:44.369419+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 4
confidence: 1
---
# Summary

A background curator attempt to patch the "session-consolidation" skill was refused because the skill is user-owned rather than curator-managed. The patch would have updated pipeline/architecture documentation but cannot be applied until the skill is explicitly adopted by the curator.

## Facts
- Attempted to patch skill "session-consolidation" via skill_manage with action "patch".
- Patch content updated the skill description and architecture notes for the session consolidation pipeline.
- Result: success=false.
- Error: skill is not curator-managed (created_by=None); user-owned skills are off-limits to autonomous curation.
- Remediation: run `hermes curator adopt session-consolidation` to opt the skill into curator management.

## Concepts
- skill curation
- curator-managed skills
- session consolidation pipeline

_Importance: 4 · Confidence: 1_
