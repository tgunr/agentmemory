---
type: Observation
title: Hermes profiles list corrected — cnc removed
description: Memory entry replaced to remove nonexistent cnc profile
resource: agentmemory://observation/obs_msaxwer6_d462f61c020a
tags: ["Hermes profiles", "~/.hermes/profiles", "memory correction", "observation"]
timestamp: 2026-08-01T22:25:16.718166+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 3
confidence: 1
---
# Summary

The memory engine replaced an entry that incorrectly listed a `cnc` profile among Hermes profiles. The correction confirms only 9 real profiles exist on disk under ~/.hermes/profiles/ and explicitly states `cnc` must not be invented. This prevents hallucination of a nonexistent profile in future agent context.

## Facts
- 9 Hermes profiles exist on disk under ~/.hermes/profiles/
- Profile names: ai, cc, default, develop, ollama, personal, pveroot, ranch, shop
- ai is for hermes-agent dev; cc is for Carlton Crafted business
- No cnc profile exists — must not be invented
- Memory usage after edit: 93% — 2,053/2,200 chars, 7 entries
- Edit succeeded: entry replaced, message "Entry replaced."

## Concepts
- Hermes profiles
- ~/.hermes/profiles
- memory correction

## Files
- `~/.hermes/profiles/`

_Importance: 3 · Confidence: 1_
