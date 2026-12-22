---
type: file_edit
title: Update Texas landlord-tenant skill with re-export and financial note
description: Edited SKILL.md workflow for eviction transcript export and financial evidence
resource: agentmemory://observation/obs_mu5nnpp2_783e21bc4380
tags: ["Texas landlord-tenant skill", "eviction transcript re-export", "database-to-file export", "financial evidence breakdown", "court package and JOP script", "rent and electric cost components", "file_edit"]
timestamp: 2026-09-17T14:59:08.627443+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

A patch to the Texas landlord-tenant skill added an explicit re-export fallback for incomplete or missing message transcripts, requiring direct database export into one consolidated file under /Users/davec/Downloads/Eviction/ scoped to the user's start date. It also appended a financial-evidence clarification to the court/JOP workflow: the user's standard combined obligation is $400 rent plus $200 electric, totaling $600/month, and combined figures must be broken down before use. The edit succeeded; no linter ran for Markdown.

## Facts
- Added workflow step 6: if the user says the transcript is incomplete or missing messages, re-export directly from the database into one consolidated file in /Users/davec/Downloads/Eviction/ rather than reusing prior exports, scoped from the user-specified start date.
- The inserted text numbers the re-export step 6 and financial evidence step 7.
- Updated financial evidence guidance to require extracting explicit component breakdowns from texts or agreements before composing tables or scripts; if a combined figure such as $600 appears, verify whether it is rent + electric or rent-only and never present a combined total without its components in court docs and JOP script.
- Added user-specific standard: combined obligation is $400 rent + $200 electric = $600/month.
- Patch succeeded and modified /Users/davec/.hermes/skills/texas-landlord-tenant/SKILL.md; linter was skipped for .md files.

## Concepts
- Texas landlord-tenant skill
- eviction transcript re-export
- database-to-file export
- financial evidence breakdown
- court package and JOP script
- rent and electric cost components

## Files
- `/Users/davec/.hermes/skills/texas-landlord-tenant/SKILL.md`

_Importance: 5 · Confidence: 1_
