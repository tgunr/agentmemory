---
type: FileRead
title: Read iMessage reference doc (lines 81+): evidence export procedure
description: /Users/davec/.hermes/skills/apple/macos-integrations/references/imessage.md
resource: agentmemory://observation/obs_mu5p3x1m_fc56a140dddb
tags: ["iMessage evidence export", "attributedBody decoding", "imessage-exporter", "court-ready transcript", "fileread"]
timestamp: 2026-09-17T15:39:44.261682+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 4
confidence: 1
---
# Summary

The read retrieved the latter portion of the iMessage reference doc, covering the example send workflow and the full evidence-export procedure using imessage-exporter. It documents handle identification, per-handle export with date bounds, merging group chats, consolidated markdown output, and key pitfalls around attributedBody blobs and local attachment paths.

## Facts
- File is the iMessage/macOS integration reference doc; this read covered lines 81 to end (truncated at ~155)
- Section "Example Workflow" shows find chat via `imsg chats --limit 20 --json | jq`, confirm with user, then `imsg send --to ... --text ...`
- "Evidence Export (Full Transcript)" section documents using `imessage-exporter` for court-ready transcripts when older messages have empty `text` fields
- `imessage-exporter` installed via `brew install imessage-exporter`; requires Full Disk Access for Terminal/IDE
- Procedure: identify handles in chat.db, export per handle with date bounds, parse raw txt, merge group chats, write consolidated markdown, verify completeness
- Pitfall: older RCS/iMessage messages store content in binary `attributedBody` blobs, not `text`; `imessage-exporter` decodes them, hand-rolled Python decoders return binary noise
- Group chats export to separate files and must be merged; attachment paths are local and non-portable; read receipts and tapbacks should be stripped
- Court-ready output: one consolidated markdown file in the case directory with header, legend, body grouped by date, footer

## Concepts
- iMessage evidence export
- attributedBody decoding
- imessage-exporter
- court-ready transcript

## Files
- `/Users/davec/.hermes/skills/apple/macos-integrations/references/imessage.md`

_Importance: 4 · Confidence: 1_
