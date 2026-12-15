---
type: CommandRun
title: Explore Himalaya CLI help
description: Checking himalaya envelope list and general help options
resource: agentmemory://observation/obs_mxnriom8_d813f655c73b
tags: ["CLI help", "Email backend", "Mailbox management", "himalaya CLI", "commandrun"]
timestamp: 2026-12-14T21:06:10.592062+00:00
source: agentmemory
session_id: local-2f3b87b154ce50c6b7a93e6d4da548a26b15116c4b8a993729fbb5c73c2f2fa3
importance: 2
confidence: 1
---
# Summary

The user executed help commands to understand the Himalaya CLI syntax and available options for managing envelopes and mailboxes. This is part of the initial exploration of the tool's capabilities and command structure.

## Facts
- Ran `himalaya envelope list --help` and `himalaya --help`
- `himalaya envelope list` supports mailbox selection via `-m/--mailbox`
- Supports multiple backends: imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp
- Config can be overridden with `--config` or via `HIMALAYA_CONFIG` env var
- Account selection via `-a/--account` maps to TOML configuration entries

## Concepts
- CLI help
- Email backend
- Mailbox management
- himalaya CLI

## Files
- `himalaya`

_Importance: 2 · Confidence: 1_
