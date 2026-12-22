---
type: file_edit
title: Updated Texas landlord-tenant skill chat.db pitfalls
description: Corrected the epoch filter sign and added RCS/iMessage plus outgoing-message export caveats
resource: agentmemory://observation/obs_mu5nnfe5_c01397a5ea21
tags: ["SQLite chat.db", "Apple Cocoa epoch nanoseconds", "attributedBody blob", "RCS/iMessage", "SQL JOIN handle_id", "is_from_me", "chat_message_join", "Texas landlord-tenant law", "file_edit"]
timestamp: 2026-09-17T14:58:55.274916+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

A patch to the texas-landlord-tenant SKILL.md corrected the Apple epoch date-filter sign and expanded pitfalls for iMessage/RCS data quality and outgoing-message joins. This matters because incorrect date math returns zero rows and naive handle joins miss outgoing messages, affecting transcript evidence for landlord-tenant analysis.

## Facts
- Updated /Users/davec/.hermes/skills/texas-landlord-tenant/SKILL.md Pitfalls section: Apple chat.db message.date is nanoseconds since 2001-01-01; the SQL WHERE cutoff uses minus the epoch offset: (strftime('%s','<cutoff>') - 978307200) * 1000000000, while display conversion uses plus; mixing the signs returns zero rows.
- Added pitfall: many RCS/iMessage messages, especially earlier in a conversation, have empty text because content lives in attributedBody blobs; export metadata anyway and note the limitation, since substantive text evidence usually appears only from late July onward.
- Added pitfall: outgoing messages may have handle_id 0 or NULL; a JOIN handle ON message.handle_id = handle.ROWID drops those outgoing rows, so for complete coverage also query chat_message_join on known chat ROWIDs and include is_from_me=1 rows.
- Preserved Pitfalls guidance that accepting rent after a 30-day termination notice can revive month-to-month tenancy; either refuse payment or accept only with a written receipt stating use and occupancy only and no waiver of notice.
- Preserved guidance that self-help is prohibited before writ execution, including no lockouts or utility shutoffs, with Texas Property Code § 92.0081 and § 92.018 creating civil and criminal liability.
- Preserved guidance that a texted notice alone is insufficient; door-post plus timestamped photo is required, and text can supplement but not replace physical posting.

## Concepts
- SQLite chat.db
- Apple Cocoa epoch nanoseconds
- attributedBody blob
- RCS/iMessage
- SQL JOIN handle_id
- is_from_me
- chat_message_join
- Texas landlord-tenant law

## Files
- `/Users/davec/.hermes/skills/texas-landlord-tenant/SKILL.md`

_Importance: 5 · Confidence: 1_
