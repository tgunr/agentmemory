---
type: discovery
title: Apple Mail on-disk search skill loaded
description: Skill apple-mail v1.0.0 provides fallback guidance for reading Apple Mail messages via ~/Library/Mail/V10
resource: agentmemory://observation/obs_mxkhghu8_df5e294405d6
tags: ["Apple Mail", "emlx", "mbox", "macOS mail search", "grep literal matching", "AppleScript mailbox queries", "Spotlight mdfind indexing limits", "IMAP himalaya CLI", "discovery"]
timestamp: 2026-12-12T14:01:13.808169+00:00
source: agentmemory
session_id: local-ec10e594fafcb1eaa922ad57d9eb3c35ca34b01c639f87328d49f88cfb4201fa
importance: 4
confidence: 1
---
# Summary

The agent loaded the apple-mail skill after a successful tool call. The skill documents a reliable on-disk grep strategy for Apple Mail because standard IMAP, AppleScript, MCP, and Spotlight routes can fail or hang. This matters for searching warranty/support messages and other Mail content when normal mail tools are unavailable.

## Facts
- skill_view returned apple-mail version 1.0.0, author Hermes Agent, license MIT, tags apple, mail, macos, search, emlx, warranty, support.
- Reliable method is grepping ~/Library/Mail/V10; friendly routes are unreliable: himalaya only uses its own IMAP account, AppleScript can hang 60+ seconds even for message counts, mcp__apple_mcp__mail can drop connections, and mdfind/Spotlight does not index Mail message content and returns zero results for content queries.
- Mail store layout: ~/Library/Mail/V10/<ACCOUNT-UUID>/<MAILBOX>.mbox/<ACCOUNT-UUID>/Data/<a>/<b>/<c>/Messages/<id>.emlx; one account UUID directory contains one .mbox directory per mailbox such as INBOX, Sent Messages, Archive, Drafts, Junk, Orders, and Deleted Messages.
- Account names can be listed quickly with osascript -e 'tell application "Mail" to get name of every account'; if AppleScript is wedged, use ls ~/Library/Mail/V10 and map UUID directories manually.
- Search one term per grep invocation; multi-term loops over V10 can exit 255 with empty output. Use sequential single-term greps or scripts/grep_mail.sh "print head"; search variants print head, printhead, and print-head because grep is literal and a zero hit for one spelling does not prove absence.
- Quote paths containing spaces such as Sent Messages.mbox and Deleted Messages.mbox; use ./ or -- for filenames beginning with hyphen. Sent-mail false positives are a known pitfall; observation content was truncated after that warning.

## Concepts
- Apple Mail
- emlx
- mbox
- macOS mail search
- grep literal matching
- AppleScript mailbox queries
- Spotlight mdfind indexing limits
- IMAP himalaya CLI
- MCP mail tool reliability

## Files
- `~/Library/Mail/V10`
- `scripts/grep_mail.sh`

_Importance: 4 · Confidence: 1_
