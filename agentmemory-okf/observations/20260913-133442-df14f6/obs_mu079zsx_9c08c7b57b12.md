---
type: decision
title: Created residential-evictions legal skill with Texas reference
description: skill_manage operation creating legal procedure framework
resource: agentmemory://observation/obs_mu079zsx_9c08c7b57b12
tags: ["residential eviction procedure", "self-help eviction prohibition", "forcible detainer", "verbal tenancy", "Apple Messages timestamp conversion", "decision"]
timestamp: 2026-09-13T19:21:43.804037+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 7
confidence: 1
---
# Summary

A legal skill named residential-evictions was created to standardize residential eviction procedures for informal and verbal tenancies. The skill establishes a jurisdiction-aware workflow with mandatory court-process-only rules, specific Texas and Indiana references, evidence collection via Apple Messages export, and strict prohibitions against self-help eviction. A Texas-specific reference file was also written defining notice periods and service rules.

## Facts
- Skill "residential-evictions" version 1 created under category "legal" in SKILL.md
- Global procedure covers notice drafting, court filing, evidence collection, and abandoned property handling for informal/verbal tenancies
- Golden rule prohibits self-help eviction: no lock changes, utility shutoffs, or property removal before writ of possession executed by law enforcement
- Texas reference file references/texas-forcible-detainer.md specifies 3-day nonpayment notice and 30-day month-to-month/verbal tenancy notice
- Apple Messages export uses scripts/export_messages.py; timestamps are Apple absolute time (nanoseconds since 2001-01-01 UTC), not Unix timestamps
- Evidence and notices output to ~/Downloads as Markdown; user prints to PDF

## Concepts
- residential eviction procedure
- self-help eviction prohibition
- forcible detainer
- verbal tenancy
- Apple Messages timestamp conversion

## Files
- `SKILL.md`
- `references/texas-forcible-detainer.md`
- `references/indiana-verbal-tenancy.md`
- `scripts/export_messages.py`
- `templates/court_filing_checklist.md`

_Importance: 7 · Confidence: 1_
