---
type: CommandRun
title: skill_manage patch refused: read-before-write required
description: Attempted patch to hermes-service-debugging SKILL.md content
resource: agentmemory://observation/obs_mrtoeelb_b6e869d97740
tags: ["skill_manage read-before-write guard", "SKILL.md content loading", "hermes-service-debugging", "derived memory empty states", "commandrun"]
timestamp: 2026-07-20T20:27:15.161999+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

A patch to the hermes-service-debugging skill documentation was blocked by a read-before-write guard. The agent must first fetch the current SKILL.md content via skill_view before retrying the edit. The blocked content documented Layer 2 derived memory empty-state causes including per-provider circuit breakers, viewer proxy timeout, and expected empty lessons/actions/crystals until explicitly created.

## Facts
- Tool skill_manage with action "patch" on skill "hermes-service-debugging" returned success: false
- Error: refusing background curator patch because current SKILL.md content has not been loaded in this review turn
- Required step: call skill_view(name) for SKILL.md, or skill_view(name, file_path=...) for a supporting file, then retry the write using returned content
- Attempted patch added pitfall #42 about derived memory tiers being empty (Layer 2 stuck, circuit breakers open, viewer proxy 10s cap at src/viewer/server.ts:442)
- Reference document mentioned: references/derived-memory-empty.md

## Concepts
- skill_manage read-before-write guard
- SKILL.md content loading
- hermes-service-debugging
- derived memory empty states

## Files
- `SKILL.md`
- `references/derived-memory-empty.md`
- `src/viewer/server.ts`

_Importance: 5 · Confidence: 1_
