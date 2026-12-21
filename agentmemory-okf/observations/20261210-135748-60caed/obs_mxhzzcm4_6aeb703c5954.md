---
type: CommandRun
title: Updated SMB search guidance in project-new skill
description: skill_manage patch operation
resource: agentmemory://observation/obs_mxhzzcm4_6aeb703c5954
tags: ["SMB shares", "recursive search", "skill management", "project-new", "timeout avoidance", "commandrun"]
timestamp: 2026-12-10T20:16:28.060398+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 4
confidence: 1
---
# Summary

The skill_manage tool patched the project-new skill to refine the warning about unbounded searches across SMB shares. The wording was generalized from the specific `find` command with `-maxdepth` to a broader "recursive search" with depth bounding, while preserving the 5-minute timeout warning. The patch applied successfully with no errors.

## Facts
- Tool: skill_manage, action: patch, skill name: project-new
- Replaced "Never run an unbounded `find` across SMB shares" with "Never run an unbounded recursive search across SMB shares"
- Replaced "-maxdepth" guidance with "bound the depth" phrasing
- Operation successful: 1 operation applied, duration 119ms
- Task ID: 6735ccbd-2f00-4be5-a086-1966f3131df9

## Concepts
- SMB shares
- recursive search
- skill management
- project-new
- timeout avoidance

_Importance: 4 · Confidence: 1_
