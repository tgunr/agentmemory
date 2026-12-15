---
type: FileRead
title: Read Profile Consolidation Workflow
description: Accessing hermes-workspace-context reference
resource: agentmemory://observation/obs_mxmww3ap_1f33338fb78c
tags: ["profile consolidation", "skill migration", "SOUL.md persona", "cross-profile writes", "workspace migration", "fileread"]
timestamp: 2026-12-14T06:48:48.049330+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The agent retrieved the official workflow for consolidating Hermes profiles. This document outlines specific steps for migrating skills, workspace files, and user preferences while preventing data duplication in the SOUL.md persona.

## Facts
- Profile consolidation occurs when expertise overlaps or user explicitly requests a merge.
- Consolidation involves auditing skills, projects, memories, workspace files, and SOUL.md persona.
- Skill migration requires checking for duplicates in the target profile's SOUL.md before copying.
- Cross-profile writes to a target profile require the 'cross_profile=True' flag in Python tools.
- The recommended post-consolidation safety step is to archive the source profile before deletion.

## Concepts
- profile consolidation
- skill migration
- SOUL.md persona
- cross-profile writes
- workspace migration

## Files
- `references/profile-consolidation.md`

_Importance: 5 · Confidence: 1_
