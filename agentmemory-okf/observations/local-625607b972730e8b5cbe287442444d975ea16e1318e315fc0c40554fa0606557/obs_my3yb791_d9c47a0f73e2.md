---
type: CommandRun
title: himalaya CLI help and mailbox alias configuration inspected
description: Terminal command executed to view himalaya help and config.toml mailbox aliases
resource: agentmemory://observation/obs_my3yb791_d9c47a0f73e2
tags: ["himalaya email CLI", "mailbox alias configuration", "IMAP account configuration", "commandrun"]
timestamp: 2026-12-26T05:00:37.621748+00:00
source: agentmemory
session_id: local-625607b972730e8b5cbe287442444d975ea16e1318e315fc0c40554fa0606557
importance: 4
confidence: 1
---
# Summary

Ran himalaya --help and grepped the himalaya config.toml for mailbox.alias settings. The output confirms himalaya is an email CLI with multiple provider-specific subcommands, and the user's config defines mailbox aliases for a mac.com (iCloud) IMAP account and a Gmail IMAP account.

## Facts
- himalaya is a CLI to manage emails with subcommands: mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure, account, completion, manual, json-schema, help
- Config file ~/.config/himalaya/config.toml contains mailbox.alias entries for inbox, sent, drafts, trash for two email accounts
- First account: davec@mac.com, imap server imaps://imap.mail.me.com:993, aliases INBOX/Sent Messages/Drafts/Deleted Messages
- Second account: davec@carltontc.com, imap server imaps://imap.gmail.com:993, aliases [Gmail]/Sent Mail/[Gmail]/Drafts/[Gmail]/Trash
- Command exit code was 0, no error

## Concepts
- himalaya email CLI
- mailbox alias configuration
- IMAP account configuration

## Files
- `~/.config/himalaya/config.toml`

_Importance: 4 · Confidence: 1_
