---
type: discovery
title: Texas landlord-tenant eviction skill viewed
description: skill_view for texas-landlord-tenant
resource: agentmemory://observation/obs_mu5nodpb_0a4fb26c2179
tags: ["Apple Messages SQLite extraction", "Texas eviction notices", "court evidence preparation", "epoch timestamp correction", "discovery"]
timestamp: 2026-09-17T14:59:39.738872+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 3
confidence: 1
---
# Summary

The user viewed the texas-landlord-tenant skill, which defines a workflow for preparing Texas eviction notices and court evidence filings. The skill covers extracting iMessage threads from Apple's chat.db, categorizing rent and eviction-related messages, drafting statutory notices, assembling court packages, and handling financial evidence with explicit component breakdowns. It also documents pitfalls around Apple epoch timestamp filters, empty attributedBody text fields, and outgoing messages with handle_id 0.

## Facts
- Skill name: texas-landlord-tenant; description: Prepare Texas eviction notices and court evidence filings.
- Extracts Apple Messages from SQLite database /Users/davec/Library/Messages/chat.db with Apple epoch correction.
- Saves categorized message exports and notices as .md files in /Users/davec/Downloads/ using naming pattern document_type_tenant_name.md.
- Apple epoch: message.date is nanoseconds since 2001-01-01; SQL WHERE cutoff uses (strftime('%s','cutoff') - 978307200) * 1000000000, while display conversion uses plus.
- Standard combined monthly obligation is $400 rent + $200 electric = $600/month; combined figures must be broken into components in court documents and JOP scripts.
- Conditional waiver offer is void if tenant did not vacate by the specified date; record exact offer text, condition, and missed deadline as admissible evidence.
- Court filings target Montgomery County Justice Court for forcible detainer or small claims.
- Post-notice payments can revive month-to-month tenancy; must be receipted as use and occupancy only, not rent, to avoid waiving the notice.
- Outgoing messages may have handle_id 0; must also query chat_message_join on known chat ROWIDs and include is_from_me=1 rows for complete coverage.

## Concepts
- Apple Messages SQLite extraction
- Texas eviction notices
- court evidence preparation
- epoch timestamp correction

## Files
- `/Users/davec/Library/Messages/chat.db`
- `/Users/davec/Downloads/`

_Importance: 3 · Confidence: 1_
