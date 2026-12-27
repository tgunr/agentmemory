---
type: CommandRun
title: Explored himalaya email CLI help output
description: Ran himalaya --help and himalaya envelope --help to discover available commands
resource: agentmemory://observation/obs_my3pq9qk_248a18c440f0
tags: ["himalaya email CLI", "envelope management", "IMAP/JMAP backends", "commandrun"]
timestamp: 2026-12-26T01:00:24.140247+00:00
source: agentmemory
session_id: local-8b693cfe6c83c7ab52f13bb6fc8248a98b532e13610c80b37a1ed544c77394ef
importance: 4
confidence: 1
---
# Summary

Ran the himalaya CLI help commands to understand its structure. Discovered it is a multi-backend email CLI supporting IMAP, JMAP, Gmail, Microsoft Graph, Maildir, and SMTP, with a shared API for mailboxes, envelopes, flags, and messages. The envelope subcommand provides list and search operations over message headers. This establishes the tool inventory available for email-related automation.

## Facts
- himalaya CLI is installed at /opt/homebrew/bin/himalaya
- himalaya is a CLI to manage emails with subcommands: mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure, account, completion, manual, json-schema, help
- The envelope subcommand manages message headers subsets (small summaries of messages)
- envelope commands include list (ls) and search (sr) using a shared search query DSL
- Global options include -c/--config, -a/--account, -b/--backend with auto default
- Task ID: cron:4146a8cc1cca:cfb80f196347467ab3914b330d38c2a9; command completed in 544ms without error

## Concepts
- himalaya email CLI
- envelope management
- IMAP/JMAP backends

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
