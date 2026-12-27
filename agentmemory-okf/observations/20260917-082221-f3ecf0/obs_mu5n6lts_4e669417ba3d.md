---
type: discovery
title: Texas landlord-tenant eviction skill retrieved
description: Viewed skill content for texas-landlord-tenant
resource: agentmemory://observation/obs_mu5n6lts_4e669417ba3d
tags: ["Texas eviction workflow", "Apple Messages SQLite extraction", "Texas Property Code § 92.0081 and § 92.018", "court evidence packaging", "discovery"]
timestamp: 2026-09-17T14:45:50.462073+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

The agent viewed the texas-landlord-tenant skill, which defines a workflow for preparing Texas eviction notices, extracting iMessage evidence from Apple's chat.db, and assembling court filing packages for Montgomery County Justice Court. The skill includes critical legal pitfalls around Apple epoch date conversion, Texas Property Code anti-lockout and utility shutoff statutes, notice service requirements, and payment receipt language that preserves termination rights.

## Facts
- Skill name: texas-landlord-tenant; description: Prepare Texas eviction notices and court evidence filings.
- Workflow covers drafting Texas eviction notices (3-day pay-or-vacate, 30-day termination), extracting Apple Messages as court evidence, and filing in Montgomery County Justice Court.
- Extracts messages from SQLite database /Users/davec/Library/Messages/chat.db using Apple epoch correction: (strftime('%s','<cutoff>') + 978307200) * 1000000000.
- Saves all documents as .md in /Users/davec/Downloads/ using naming <document_type>_<tenant_name>.md; never overwrites existing files.
- Texas Property Code § 92.0081 prohibits lockouts and § 92.018 prohibits utility shutoffs before writ execution.
- Accepting rent after a 30-day termination notice can revive month-to-month tenancy; use use-and-occupancy receipts that do not waive the notice.
- 3-day pay-or-vacate notices must include only rent and allowed late fees, not damage or cleaning fees.
- Physical door-post with timestamped photo is required; text notice alone is insufficient under Texas law.

## Concepts
- Texas eviction workflow
- Apple Messages SQLite extraction
- Texas Property Code § 92.0081 and § 92.018
- court evidence packaging

## Files
- `/Users/davec/Library/Messages/chat.db`
- `/Users/davec/Downloads/`

_Importance: 5 · Confidence: 1_
