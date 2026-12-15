---
type: CommandRun
title: List Himalaya email envelopes
description: Running himalaya envelope list to inspect mailbox content
resource: agentmemory://observation/obs_mtwwnnby_dd10305f3b4b
tags: ["IMAP protocol", "email envelopes", "CLI", "imap_codec", "commandrun"]
timestamp: 2026-09-11T12:01:06.521537+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_070039
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes using the Himalaya CLI. The output provides a tabular view of recent emails and reveals some IMAP protocol warnings during the fetch process.

## Facts
- Command used: himalaya envelope list --account default
- The output shows several recent emails with IDs ranging from 112166 to 112175
- IMAP warnings present: missing text in imap_codec and missing UNSEEN OK untagged response
- HIGHESTMODSEQ is 15426367

## Concepts
- IMAP protocol
- email envelopes
- CLI
- imap_codec

_Importance: 2 · Confidence: 1_
