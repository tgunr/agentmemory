---
type: Error
title: Failed to write skill reference file
description: write_file attempt for skill 'session-transfer' rejected by curator
resource: agentmemory://observation/obs_mtaj93ms_963e4e3a8040
tags: ["skill management", "autonomous curation", "hermes curator", "error"]
timestamp: 2026-08-26T20:14:56.929993+00:00
source: agentmemory
session_id: 20260826_150154_1f78d2
importance: 5
confidence: 1
---
# Summary

The attempt to create a reference file for the 'session-transfer' skill failed because the skill is user-owned and not currently managed by the curator. The system requires an explicit adoption step to allow autonomous curation of this skill.

## Facts
- Attempted to write 'references/bulk-session-transfer.md' via skill_manage
- Skill 'session-transfer' is not curator-managed (created_by=None)
- Autonomous curation is prohibited for user-owned skills
- Resolution requires running 'hermes curator adopt session-transfer'

## Concepts
- skill management
- autonomous curation
- hermes curator

## Files
- `references/bulk-session-transfer.md`

_Importance: 5 · Confidence: 1_
