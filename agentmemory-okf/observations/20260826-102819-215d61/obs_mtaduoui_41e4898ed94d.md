---
type: Error
title: Skill write_file failed: ownership restriction
description: Attempted to save research procedure to references/sourcing-lookup.md
resource: agentmemory://observation/obs_mtaduoui_41e4898ed94d
tags: ["skill management", "curator adoption", "permission error", "error"]
timestamp: 2026-08-26T17:43:46.503127+00:00
source: agentmemory
session_id: 20260826_102819_215d61
importance: 5
confidence: 1
---
# Summary

The attempt to write a new research procedure for sourcing and purchasable item lookup was blocked because the skill is not under curator management. The system requires explicit adoption of the skill before background curation via write_file is permitted.

## Facts
- Action 'write_file' for skill 'research-tools' failed
- The skill is user-owned (created_by=None) and not curator-managed
- Autonomous curation is prohibited for user-owned skills
- Resolution requires running `hermes curator adopt research-tools`

## Concepts
- skill management
- curator adoption
- permission error

## Files
- `references/sourcing-lookup.md`

_Importance: 5 · Confidence: 1_
