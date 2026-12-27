---
type: FileRead
title: Read mail triage state JSON file
description: Hermes mail-triage-state.json at /Users/davec/.hermes/mail-triage-state.json
resource: agentmemory://observation/obs_mxysxt0u_11dbbe2d7ba7
tags: ["mail triage state", "Hermes mail triage", "IMAP email processing", "scored_candidates", "recurring_not_resent", "fileread"]
timestamp: 2026-12-22T14:31:23.694172+00:00
source: agentmemory
session_id: local-a4b5499cbcd9bcac265afae8bf9243181981dfb08c28b8c8362285fe0c3e24f5
importance: 3
confidence: 1
---
# Summary

Read the Hermes mail triage state file, which records the results of an automated IMAP email triage run across iCloud and Gmail INBOXes. The state shows scored candidate emails, recurring items already handled, and confirms no manager/family mail or mutations occurred during the run.

## Facts
- Tool: read_file, path: /Users/davec/.hermes/mail-triage-state.json, status: ok, duration: 24ms
- File size: 1769 bytes, 27 lines, not binary, not truncated, not found: false
- Last run UTC: 2026-12-21T02:00:00Z; previous run: 2026-12-20T17:30:00Z
- Source: himalaya v2.1.0 IMAP, accounts default (iCloud davec@mac.com) + gmail (davec@carltontc.com), INBOX
- Newest message IDs: default 369820, gmail 114817
- Surfaced items: empty; scored candidates: 5 items (FedEx, USAA bill, VA appointment, PwnCNC review, Kilo Code receipt)
- Recurring not resent: 4 items (GoDaddy domain, Sanoid/Syncoid warnings, VoIP.ms balance, SubQ free trial)
- no_manager_or_family_mail: true; mutations: none (no send/delete/archive/label/drafts)

## Concepts
- mail triage state
- Hermes mail triage
- IMAP email processing
- scored_candidates
- recurring_not_resent

## Files
- `/Users/davec/.hermes/mail-triage-state.json`

_Importance: 3 · Confidence: 1_
