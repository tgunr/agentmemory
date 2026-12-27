---
type: discovery
title: texas-landlord-tenant skill viewed
description: skill_view returned full Texas eviction workflow document
resource: agentmemory://observation/obs_mu5j9m1c_df003f396ce7
tags: ["Texas eviction notices", "Apple Messages SQLite extraction", "Texas Property Code § 92.0081 § 92.018", "court evidence packaging", "Apple epoch correction", "discovery"]
timestamp: 2026-09-17T12:56:12.236929+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the complete texas-landlord-tenant skill document, which defines a workflow for drafting Texas eviction notices, extracting and categorizing Apple Messages as court evidence, and assembling filing packages for Montgomery County Justice Court. It includes critical technical details on Apple epoch date handling in SQLite, Texas Property Code restrictions on self-help eviction tactics, and strict output standards for markdown files and payment receipt language.

## Facts
- Skill name: texas-landlord-tenant; description: Prepare Texas eviction notices and court evidence filings.
- Extracts Apple Messages from /Users/davec/Library/Messages/chat.db using Apple epoch correction: (strftime('%s','<cutoff>') + 978307200) * 1000000000 for nanoseconds since 2001-01-01.
- Saves all documents as .md in /Users/davec/Downloads/ using naming <document_type>_<tenant_name>.md; never overwrites existing files.
- Payment receipts must state: "Payment accepted for use and occupancy only, not as rent. Does not waive [specific notice]."
- Texas Property Code § 92.0081 prohibits lockouts and § 92.018 prohibits utility shutoffs; self-help is prohibited before writ execution.
- 3-day pay-or-vacate notice includes only rent and allowed late fees; text notice alone is insufficient, door-post with timestamped photo required.
- Post-notice rent payment can revive month-to-month tenancy unless receipt explicitly states use and occupancy only and does not waive the notice.
- Court evidence packages produced in markdown and print-ready HTML for Montgomery County Justice Court forcible detainer or small claims.

## Concepts
- Texas eviction notices
- Apple Messages SQLite extraction
- Texas Property Code § 92.0081 § 92.018
- court evidence packaging
- Apple epoch correction

## Files
- `/Users/davec/Library/Messages/chat.db`
- `/Users/davec/Downloads/`

_Importance: 5 · Confidence: 1_
