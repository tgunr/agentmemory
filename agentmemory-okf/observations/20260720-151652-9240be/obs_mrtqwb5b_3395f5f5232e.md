---
type: Error
title: skill_manage write_file failed: missing file_content parameter
description: Attempted to write a skill file about agentmemory pipeline but used wrong parameter name
resource: agentmemory://observation/obs_mrtqwb5b_3395f5f5232e
tags: ["agentmemory pipeline", "circuit breaker", "viewer proxy timeout", "memory tiers", "error"]
timestamp: 2026-07-20T21:37:09.732942+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 4
confidence: 1
---
# Summary

A write_file attempt via skill_manage failed because the parameter was named "content" instead of "file_content". The intended file documented the agentmemory pipeline architecture and its two failure modes. The write needs to be retried with the correct parameter name.

## Facts
- Tool call: skill_manage with action "write_file" returned error "file_content is required for 'write_file'."
- The content was a skill document about the agentmemory two-layer pipeline: Layer 1 (capture) works, Layer 2 (derive) is LLM-backed and gated
- Key facts from content: semantic facts need >=5 summaries + successful LLM call; lessons only via explicit mem::lesson-save; crystals need >=1 done/cancelled action; actions never auto-created; procedural needs >=2 recurring patterns; insights need raw material
- Two failure modes: A) LLM circuit breaker open/flapping (separate breaker per createProvider call); B) viewer proxy caps calls at 10s (src/viewer/server.ts:442 setTimeout abort)
- Direct REST port 3111 with Bearer secret needed to bypass viewer proxy timeout

## Concepts
- agentmemory pipeline
- circuit breaker
- viewer proxy timeout
- memory tiers

## Files
- `src/viewer/server.ts`

_Importance: 4 · Confidence: 1_
