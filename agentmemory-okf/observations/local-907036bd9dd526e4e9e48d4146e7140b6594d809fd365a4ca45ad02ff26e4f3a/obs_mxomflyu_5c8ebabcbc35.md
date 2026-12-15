---
type: CommandRun
title: himalaya message read --help
description: Exploring himalaya CLI message reading capabilities
resource: agentmemory://observation/obs_mxomflyu_5c8ebabcbc35
tags: ["CLI help documentation", "MIME parts", "RFC 5322", "himalaya CLI", "email protocols", "commandrun"]
timestamp: 2026-12-15T11:31:35.286373+00:00
source: agentmemory
session_id: local-907036bd9dd526e4e9e48d4146e7140b6594d809fd365a4ca45ad02ff26e4f3a
importance: 2
confidence: 1
---
# Summary

The user executed the help command for the himalaya CLI 'message read' subcommand to understand its arguments and output formats. This provides the necessary context for reading specific emails and handling attachments via CLI.

## Facts
- himalaya message read displays a header block (Date, From, To, Cc, Subject) and MIME part summaries.
- HTML parts are summarized unless they are the sole text part.
- The [ID] shown in message read matches the ID required for attachments download.
- Available flags include --raw (RFC 5322 bytes), --json (full parsed message), and --seen (mark as read).
- Supports multiple backends: imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp.

## Concepts
- CLI help documentation
- MIME parts
- RFC 5322
- himalaya CLI
- email protocols

_Importance: 2 · Confidence: 1_
