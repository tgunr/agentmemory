---
type: discovery
title: Texas Landlord-Tenant Skill Definition
description: Reviewing the SKILL.md documentation for eviction workflows
resource: agentmemory://observation/obs_mucwycqp_55c9603e449e
tags: ["Texas eviction law", "Apple Messages SQLite extraction", "Legal evidence preparation", "financial reconciliation", "discovery"]
timestamp: 2026-09-22T16:53:44.827938+00:00
source: agentmemory
session_id: 20260922_115314_4c4446
importance: 7
confidence: 1
---
# Summary

The user retrieved the definition for the 'texas-landlord-tenant' skill. This document outlines the specific procedures for message extraction, financial reconciliation, and notice drafting required for Texas eviction processes in Montgomery County.

## Facts
- Skill name: texas-landlord-tenant
- Primary goal: Prepare Texas eviction notices, extract Apple Messages evidence, and prepare court filings.
- Evidence extraction: Uses SQLite against `/Users/davec/Library/Messages/chat.db` with Apple epoch correction.
- Financial rules: Must break down combined figures (e.g., $400 rent + $200 electric = $600); never present combined totals without component breakdown.
- Storage paths: `/Users/davec/Downloads/Eviction/` or `/Users/davec/Documents/Eviction/`.
- Documentation style: Factual, non-threatening language; state consequences as facts rather than threats.

## Concepts
- Texas eviction law
- Apple Messages SQLite extraction
- Legal evidence preparation
- financial reconciliation

## Files
- `.hermes/skills/texas-landlord-tenant/SKILL.md`

_Importance: 7 · Confidence: 1_
