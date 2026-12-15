---
type: discovery
title: Skill Discovery: Texas Landlord-Tenant Workflow
description: Detailed procedural documentation for Texas eviction and evidence preparation
resource: agentmemory://observation/obs_mudtao7y_e44991ddd7a7
tags: ["Texas eviction law", "SQLite message extraction", "Apple epoch correction", "Evidence preparation", "Payment reconciliation", "discovery"]
timestamp: 2026-09-23T07:59:07.292734+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 7
confidence: 1
---
# Summary

The system retrieved the 'texas-landlord-tenant' skill definition, which outlines a highly specific workflow for managing evictions in Texas. It covers message extraction, evidence categorization, financial reconciliation (specifically rent vs. electric), and legal document drafting standards.

## Facts
- Workflow includes drafting 3-day pay-or-vacate and 30-day termination notices.
- Evidence extraction involves running SQLite queries against `/Users/davec/Library/Messages/chat.db` with Apple epoch correction.
- Standard financial obligation for this user is $400 rent + $200 electric = $600/month.
- Electric calculations must use actual meter readings from photos rather than averages.
- Outputs should be saved as .md files in `/Users/davec/Downloads/Eviction/` or `/Users/davec/Documents/Eviction/`.
- Requires specific handling for conditional waiver offers and dual-track trespass (criminal vs. civil).

## Concepts
- Texas eviction law
- SQLite message extraction
- Apple epoch correction
- Evidence preparation
- Payment reconciliation

## Files
- `/Users/davec/Library/Messages/chat.db`
- `/Users/davec/Downloads/Eviction/`
- `/Users/davec/Documents/Eviction/`

_Importance: 7 · Confidence: 1_
