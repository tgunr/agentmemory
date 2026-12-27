---
type: discovery
title: Texas landlord-tenant eviction skill overview
description: Skill for preparing Texas eviction notices and court evidence filings
resource: agentmemory://observation/obs_mucivs5j_0168cf6ed3a1
tags: ["Texas eviction workflow", "Apple Messages SQLite extraction", "forcible detainer", "Montgomery County Justice Court", "Apple epoch date correction", "discovery"]
timestamp: 2026-09-22T10:19:50.209322+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 7
confidence: 1
---
# Summary

Viewed the texas-landlord-tenant skill which provides a full workflow for Texas eviction cases: extracting Apple Messages as court evidence, drafting notices, assembling court packages, and filing in Montgomery County Justice Court. Includes critical pitfalls around Apple epoch date filtering, empty text fields in attributedBody, and outgoing message handle_id handling. Financial evidence rules require component breakdown verification and conditional waiver documentation.

## Facts
- Skill name: texas-landlord-tenant; description: Prepare Texas eviction notices and court evidence filings
- Procedure: extract Apple Messages from /Users/davec/Library/Messages/chat.db with Apple epoch correction; categorize into rent/eviction/full-thread exports as .md in /Users/davec/Downloads/
- Draft markdown notices in /Users/davec/Downloads/ using templates in references/; create payment receipt, service log, evidence summary, court contacts
- Apple epoch: message.date is nanoseconds since 2001-01-01; SQL WHERE cutoff uses minus epoch offset (strftime('%s','cutoff') - 978307200) * 1e9; display uses plus
- RCS/iMessage empty text fields: content often in attributedBody blobs; substantive text usually appears from late July onward
- Outgoing messages may have handle_id 0; use chat_message_join on known chat ROWIDs and include is_from_me=1 rows for complete coverage
- Output standards: .md files in /Users/davec/Downloads/, descriptive names, never overwrite, create new variants
- Payment receipts must state "Payment accepted for use and occupancy only, not as rent. Does not waive [specific notice]."
- Standard combined obligation: $400 rent + $200 electric = $600/month; always verify component breakdown before presenting totals
- Conditional waiver offer: if landlord waived arrears conditioned on vacating by a date and tenant did not vacate, waiver is void; record exact offer text, condition, missed deadline
- Post-notice payment resets tenancy; accept only with written receipt stating use and occupancy only
- Court target: Montgomery County Justice Court; forcible detainer or small claims

## Concepts
- Texas eviction workflow
- Apple Messages SQLite extraction
- forcible detainer
- Montgomery County Justice Court
- Apple epoch date correction

## Files
- `/Users/davec/Library/Messages/chat.db`

_Importance: 7 · Confidence: 1_
