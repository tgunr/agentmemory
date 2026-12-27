---
type: file_edit
title: Add imessage-exporter evidence export workflow to iMessage skill
description: Appended full transcript export guidance to the macOS iMessage skill reference
resource: agentmemory://observation/obs_mu5p3b4r_7cff95d5b8fc
tags: ["imessage-exporter", "iMessage", "attributedBody", "chat.db", "sqlite3", "court-ready transcript", "macOS integrations", "Full Disk Access", "file_edit"]
timestamp: 2026-09-17T15:39:15.863930+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 6
confidence: 1
---
# Summary

A documentation patch appended a detailed imessage-exporter workflow to the macOS iMessage skill reference. It explains how to produce consolidated, court-ready transcripts when direct message exports miss older message content stored in attributedBody blobs. The guidance includes installation, export commands, parsing and merging steps, pitfalls, and preservation rules.

## Facts
- Patched /Users/davec/.hermes/skills/apple/macos-integrations/references/imessage.md and appended an Evidence Export (Full Transcript) section after the existing Example Workflow.
- The new section says to use imessage-exporter when a user needs a complete court-ready transcript, especially when older messages have empty text fields because content is stored in attributedBody blobs that imsg and raw sqlite3 queries miss.
- Install is via brew install imessage-exporter, and it requires Full Disk Access for Terminal or IDE under System Settings to Privacy to Full Disk Access.
- Use cases include requests for all messages, full history, complete transcript or court evidence; direct sqlite3 or imsg exports showing empty text for older messages; and needing one consolidated markdown covering multiple handles, date ranges and group chats.
- Procedure covers identifying handles with a sqlite3 query against /Library/Messages/chat.db, exporting per handle or chat with imessage-exporter using -f txt, -o, --custom-name, -t, -s and -e date bounds, parsing line-numbered txt, merging group-chat exports, writing one consolidated markdown file with header, legend, body by date and footer, and verifying early, middle and late segments.
- Pitfalls note that attributedBody holds real content for older RCS and iMessage messages, group chats export to separate files, attachment paths are local and should be omitted unless the attachment is an exhibit, read receipts and tapbacks should be stripped unless evidence, date filters use local timezone, and empty text does not mean a message is unrecoverable.
- Court-ready rules require markdown in the case directory, one consolidated transcript, verbatim text without summarization, metadata such as date range handle list and export tool for chain of custody, and non-destructive writing of a new variant file instead of overwriting the original.
- The patch succeeded and added 63 lines to the reference file.

## Concepts
- imessage-exporter
- iMessage
- attributedBody
- chat.db
- sqlite3
- court-ready transcript
- macOS integrations
- Full Disk Access

## Files
- `/Users/davec/.hermes/skills/apple/macos-integrations/references/imessage.md`

_Importance: 6 · Confidence: 1_
