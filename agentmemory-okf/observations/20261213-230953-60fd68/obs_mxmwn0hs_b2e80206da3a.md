---
type: FileRead
title: Read Profile Consolidation Workflow
description: Reviewing documentation for merging Hermes profiles
resource: agentmemory://observation/obs_mxmwn0hs_b2e80206da3a
tags: ["profile consolidation", "skill migration", "cross-profile writes", "persona merging", "workspace migration", "fileread"]
timestamp: 2026-12-14T06:41:44.512870+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The agent retrieved the 'hermes-workspace-context' documentation to understand the standard procedure for consolidating multiple user profiles. This includes specific technical requirements like cross-profile write flags and file path updates during migration.

## Facts
- Consolidation involves auditing skills, projects, memories, workspace files, and SOUL.md.
- Skill migration should avoid duplicates; unique knowledge is copied, overlaps with target SOUL.md are skipped.
- Cross-profile writes require the `cross_profile=True` flag in the `write_file` function.
- Workspace files must be migrated and path references updated in `projects.yaml`.
- Merging `USER.md` requires preserving the § separator between entries.
- The recommended workflow is to archive source profiles before deletion for safety.

## Concepts
- profile consolidation
- skill migration
- cross-profile writes
- persona merging
- workspace migration

## Files
- `references/profile-consolidation.md`

_Importance: 5 · Confidence: 1_
