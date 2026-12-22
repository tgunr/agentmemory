---
type: CommandRun
title: Checked himalaya version and INBOX listing syntax
description: Himalaya v2.1.0 installed; --folder flag is unsupported by envelope list
resource: agentmemory://observation/obs_mxxdgf8o_5943289b3f34
tags: ["himalaya CLI", "email mail client", "envelope list command", "CLI argument syntax", "commandrun"]
timestamp: 2026-12-21T14:30:12.264903+00:00
source: agentmemory
session_id: local-12829d32f6cbb87474c57715014ab923ffedd6514da111790c40c255ece1f607
importance: 2
confidence: 1
---
# Summary

A terminal check verified the installed himalaya email CLI version and attempted to list the default account's INBOX. The invocation was accepted but rejected because this himalaya version does not support the --folder flag, so no mailbox contents were returned.

## Facts
- Himalaya v2.1.0 with features smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, and pimdir, built for macOS aarch64.
- Command used /opt/homebrew/bin/himalaya envelope list --account default --folder INBOX --page-size 25.
- The command failed with "error: unexpected argument '--folder' found"; himalaya usage is envelope list --account <NAME>.

## Concepts
- himalaya CLI
- email mail client
- envelope list command
- CLI argument syntax

_Importance: 2 · Confidence: 1_
