---
type: file_write
title: VA Disability Benefits legal skill created with TDIU work rules reference
description: skill_manage created legal skill va-disability-benefits and references/tdiu-work-rules.md
resource: agentmemory://observation/obs_mw91ng4a_a851dc2a910f
tags: ["VA disability benefits", "TDIU (Total Disability based on Individual Unemployability)", "38 C.F.R. § 4.16(a) marginal employment", "skill_manage", "legal skill authoring", "file_write"]
timestamp: 2026-11-09T09:13:34.038369+00:00
source: agentmemory
session_id: local-dea590cd4dd46651e8c68ac043e0db21e5690339106236d9f290001a269d363f
importance: 5
confidence: 1
---
# Summary

The Hermes agent used skill_manage to create a legal skill for advising veterans on VA disability benefits, focusing on TDIU work and income rules. The skill includes procedures for extracting letter fields, classifying ratings, quoting regulations verbatim from Cornell LII, and structuring answers as ranked safety tiers with monthly/annual risk deltas. A companion reference file references/tdiu-work-rules.md was written; remaining lint warning points to missing references/markdown-to-pdf.md.

## Facts
- Created skill "va-disability-benefits" category legal version 1.0.0 author Hermes Agent license MIT with tags legal, va, benefits, tdiu, disability, income
- Skill covers reading VA rating letters, classifying TDIU vs schedular 100%, quoting 38 C.F.R. § 4.16(a) marginal-employment test, and answering in safety tiers with quantified downside
- Two operations applied: create skill (file_path null) and write_file references/tdiu-work-rules.md
- Lint warnings: dangling reference to references/tdiu-work-rules.md (now created) and references/markdown-to-pdf.md (still missing)

## Concepts
- VA disability benefits
- TDIU (Total Disability based on Individual Unemployability)
- 38 C.F.R. § 4.16(a) marginal employment
- skill_manage
- legal skill authoring

## Files
- `references/tdiu-work-rules.md`

_Importance: 5 · Confidence: 1_
