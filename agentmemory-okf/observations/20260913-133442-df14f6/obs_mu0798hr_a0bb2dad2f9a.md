---
type: file_write
title: Created residential-evictions skill with Texas reference
description: skill_manage create and write_file operations
resource: agentmemory://observation/obs_mu0798hr_a0bb2dad2f9a
tags: ["residential eviction", "forcible detainer", "self-help eviction prohibition", "statutory notice periods", "Apple Messages evidence export", "abandoned property", "landlord-tenant law", "file_write"]
timestamp: 2026-09-13T19:21:08.407937+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 6
confidence: 1
---
# Summary

A new legal skill residential-evictions was created to guide residential eviction procedures globally, with jurisdiction-specific references for Texas and Indiana. The skill emphasizes court-only process, statutory notice periods, evidence collection including Apple Messages exports, and proper handling of abandoned property only after law enforcement executes writs of possession.

## Facts
- Skill residential-evictions v1 created under legal category in SKILL.md
- Global procedure covers jurisdiction identification, notice drafting, statutory waiting periods, evidence collection, court filing, and writ of possession execution
- Texas: 3-day notice for nonpayment, 30-day notice for month-to-month/verbal tenancy
- Indiana: 30-day notice for month-to-month/verbal tenancy
- Self-help eviction (lock changes, utility shutoffs, blocking access) is prohibited
- Apple Messages use absolute time (nanoseconds since 2001-01-01 UTC), not Unix timestamps
- Evidence export via scripts/export_messages.py outputs to ~/Downloads as Markdown
- Texas reference file written: references/texas-forcible-detainer.md

## Concepts
- residential eviction
- forcible detainer
- self-help eviction prohibition
- statutory notice periods
- Apple Messages evidence export
- abandoned property
- landlord-tenant law

## Files
- `SKILL.md`
- `references/texas-forcible-detainer.md`

_Importance: 6 · Confidence: 1_
