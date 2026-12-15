---
type: Error
title: Skill patch rejected by skill_manage
description: Attempted to update hermes-config-layering documentation
resource: agentmemory://observation/obs_mu9jmln8_75eead96ac25
tags: ["skill management", "autonomous curation", "configuration layering", "plugin management", "error"]
timestamp: 2026-09-20T08:17:22.960525+00:00
source: agentmemory
session_id: 20260920_030430_a1574b
importance: 4
confidence: 1
---
# Summary

An attempt was made to patch the 'hermes-config-layering' skill with updated session learnings regarding memory providers and credential conflicts. The system blocked the update because the skill is user-owned and requires explicit adoption by the curator before autonomous edits are permitted.

## Facts
- The operation failed because the skill 'hermes-config-layering' is not curator-managed (created_by=None).
- Autonomous curation is prohibited for user-owned skills.
- To allow patching, the user must run `hermes curator adopt hermes-config-layering`.

## Concepts
- skill management
- autonomous curation
- configuration layering
- plugin management

## Files
- `hermes-config-layering`

_Importance: 4 · Confidence: 1_
