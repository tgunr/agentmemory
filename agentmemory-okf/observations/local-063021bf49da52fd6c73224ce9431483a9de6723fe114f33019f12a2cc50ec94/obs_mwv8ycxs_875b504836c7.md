---
type: Error
title: skill_manage patch failure
description: Failed to update 'hermes-project-hierarchy' skill due to missing content context
resource: agentmemory://observation/obs_mwv8ycxs_875b504836c7
tags: ["skill management", "skill_view", "patch operation", "state synchronization", "error"]
timestamp: 2026-11-24T22:08:56.320814+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 5
confidence: 1
---
# Summary

An attempt to patch the 'hermes-project-hierarchy' skill failed because the system requires the current state of the skill to be explicitly loaded via skill_view before modifications can be applied. This is a safety mechanism to ensure patches are based on the most recent content.

## Facts
- The patch operation on 'hermes-project-hierarchy' failed because the current SKILL.md content was not loaded in the current turn.
- The tool requires a prior call to skill_view(name) to load content before allowing a patch/write operation.
- The failed operation attempted to update the Verification section to include `methods_projects.py` and `project_tree.py`.

## Concepts
- skill management
- skill_view
- patch operation
- state synchronization

## Files
- `hermes-project-hierarchy/SKILL.md`

_Importance: 5 · Confidence: 1_
