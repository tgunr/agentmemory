---
type: CommandRun
title: Attempted delete of skill 'podman-storage' blocked
description: Background curator tried to delete the podman-storage skill without an umbrella consolidation target
resource: agentmemory://observation/obs_mw50asj3_c6451bdf5b51
tags: ["skill management", "curator consolidation", "skill pruning", "umbrella skill", "fail-closed policy", "commandrun"]
timestamp: 2026-11-06T13:24:39.275697+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 4
confidence: 1
---
# Summary

A background curator attempted to delete the 'podman-storage' skill but was refused because the skill had not been consolidated into an existing umbrella skill. The deletion safeguard kept the skill active and enforced fail-closed behavior, indicating that archival requires explicit consolidation rather than bare pruning.

## Facts
- The skill_manage delete operation targeted the skill named 'podman-storage'.
- The operation failed with an error stating the background curator may only archive a skill it has absorbed into an umbrella.
- The API requires passing absorbed_into=<umbrella>, with the umbrella already existing, to record a verified consolidation.
- Pruning a skill with no forwarding target is not permitted; the deterministic inactivity prune handles staleness archival separately.
- The skill 'podman-storage' was kept active, and the response included _fail_closed: true.

## Concepts
- skill management
- curator consolidation
- skill pruning
- umbrella skill
- fail-closed policy

_Importance: 4 · Confidence: 1_
