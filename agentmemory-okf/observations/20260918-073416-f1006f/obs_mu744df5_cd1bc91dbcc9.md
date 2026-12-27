---
type: CommandRun
title: skill_manage batch patch refused: skill not curator-managed
description: Three patch operations attempted; entire batch rejected due to rare/skill-library-maintenance
resource: agentmemory://observation/obs_mu744df5_cd1bc91dbcc9
tags: ["skill management", "curator management", "background curation", "autonomous curation", "commandrun"]
timestamp: 2026-09-18T15:27:45.900075+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

A background curator attempted to patch three skill libraries via skill_manage, but the entire batch was rejected because rare/skill-library-maintenance is not curator-managed and user-owned skills are off-limits to autonomous curation. The error requires an explicit adoption step before curator patches can be applied to that skill.

## Facts
- skill_manage was invoked with three patch operations targeting rare/skill-library-maintenance, devops/shell-command-patterns, and macos/samba-mount-access
- Operation returned success: false with error "Refusing background curator patch for skill 'rare/skill-library-maintenance': the skill is not curator-managed (no usage record). User-owned skills are off-limits to autonomous curation."
- Error instructs to run `hermes curator adopt rare/skill-library-maintenance` to opt the skill in
- None of the three patches were applied because the batch was refused

## Concepts
- skill management
- curator management
- background curation
- autonomous curation

## Files
- `rare/skill-library-maintenance`
- `devops/shell-command-patterns`
- `macos/samba-mount-access`

_Importance: 5 · Confidence: 1_
