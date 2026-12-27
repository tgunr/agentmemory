---
type: CommandRun
title: imessage-exporter --help documentation reviewed
description: Terminal command to inspect iMessage export tool options
resource: agentmemory://observation/obs_mu5ooizm_5e7394cc12c9
tags: ["iMessage export", "chat.db database", "attachment conversion", "iOS backup decryption", "commandrun"]
timestamp: 2026-09-17T15:27:46.204373+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

Ran imessage-exporter --help to review the tool's capabilities and options for exporting iMessage data. The tool supports txt/html export, attachment conversion with multiple methods, date and conversation filtering, platform-specific database paths, and encrypted iOS backup handling.

## Facts
- The imessage-exporter binary exports iMessage data to txt or html formats
- Key options include: --diagnostics, --format (txt/html), --copy-method (clone/basic/full/disabled), --db-path, --attachment-root, --platform (macOS/iOS), --export-path
- Date filtering supported via --start-date and --end-date (YYYY-MM-DD format)
- Conversation filtering via --conversation-filter with comma-separated contact names/numbers/emails
- Encrypted iOS backups supported via --cleartext-password or interactive prompt
- Attachment conversion requires ImageMagick (images, non-macOS) and ffmpeg (audio/video)
- Default db path is /Users/davec/Library/Messages/chat.db, default export path is /Users/davec/imessage_export

## Concepts
- iMessage export
- chat.db database
- attachment conversion
- iOS backup decryption

## Files
- `/Users/davec/Library/Messages/chat.db`

_Importance: 5 · Confidence: 1_
