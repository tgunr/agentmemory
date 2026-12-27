---
type: Observation
title: Loaded texas-landlord-tenant eviction workflow skill
description: Skill content for Texas eviction notices and court evidence filings
resource: agentmemory://observation/obs_mudusbsm_2bdea9d837b4
tags: ["Texas eviction", "forcible detainer", "Montgomery County Justice Court", "Apple Messages extraction", "SQLite extraction", "payment reconciliation", "conditional waiver", "trespass reporting", "observation"]
timestamp: 2026-09-23T08:40:50.610844+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 6
confidence: 1
---
# Summary

The texas-landlord-tenant skill was loaded, outlining an eviction workflow covering Apple Messages extraction, notice drafting, evidence packaging, and Montgomery County Justice Court filings. Key details include a $600/month combined obligation of $400 rent plus $200 electric and rules for conditional waivers, dual-track trespass handling, and payment reconciliation. It matters because it defines reusable procedures, evidence standards, and output paths for the user's Texas landlord-tenant case.

## Facts
- Skill name is texas-landlord-tenant; description: Prepare Texas eviction notices and court evidence filings.
- Trigger covers 3-day pay-or-vacate, 30-day termination, barn/storage access restriction, and abandoned property notices.
- Message extraction runs SQLite against /Users/davec/Library/Messages/chat.db with Apple epoch correction.
- Categorized exports go as .md files in /Users/davec/Downloads/Eviction/ or /Users/davec/Documents/Eviction/ if accessible.
- Standard combined obligation for this user is $400 rent plus $200 electric equals $600/month; combined totals must state their components.
- Electric calculations must use actual meter readings from photos, compute total usage, total cost, and daily average for ongoing charges, reconcile against tenant payments, and state methodology.
- If a landlord offered to waive arrears conditioned on vacating by a date and the tenant did not vacate, the waiver is void; record exact offer text, condition, and missed deadline as admissible evidence.
- Dual-track trespass handling prepares both a sheriff incident report guide and a civil damages line for small claims; do not delay eviction or small claims pending a criminal outcome.
- Non-confrontational demand drafting must state the deadline, reference pending legal process as fact, explain practical need, and avoid threat language; preserve every new text as evidence immediately.
- Payment reconciliation table shows paid dates, missed dates, amounts, and totals; gaps are presented as missed obligations, not missing records.
- Re-export on demand directly from the database into one consolidated file scoped from the user-specified start date instead of reusing prior exports.
- Filing is for Montgomery County Justice Court forcible detainer or small claims.
- Drafting guidance avoids phrases like face charges and states consequences factually, such as the missing camera being part of the police report.

## Concepts
- Texas eviction
- forcible detainer
- Montgomery County Justice Court
- Apple Messages extraction
- SQLite extraction
- payment reconciliation
- conditional waiver
- trespass reporting
- JOP script
- non-confrontational demand drafting

## Files
- `/Users/davec/Library/Messages/chat.db`
- `/Users/davec/Downloads/Eviction/`
- `/Users/davec/Documents/Eviction/`

_Importance: 6 · Confidence: 1_
