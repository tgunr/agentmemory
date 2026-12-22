---
type: CommandRun
title: Explored himalaya email CLI help output
description: Ran himalaya --help and envelope list --help to discover command structure
resource: agentmemory://observation/obs_mxxywbxz_17efbc7fd214
tags: ["email CLI", "himalaya", "IMAP/JMAP", "command-line interface", "commandrun"]
timestamp: 2026-12-22T00:30:26.423295+00:00
source: agentmemory
session_id: local-3e8b13d3a599455cbcf8f1d1d650ce3108a3554c50f36a5350cb8893af91f3dc
importance: 4
confidence: 1
---
# Summary

Explored the himalaya email CLI by inspecting help output for the root command and the envelope list subcommand. The output confirms himalaya supports multiple email protocols including IMAP, JMAP, Gmail, Microsoft Graph, Maildir, M2dir, and SMTP, with envelope listing supporting pagination, mailbox filtering, and recipient rendering. This discovery clarifies the available email access primitives for the implementation.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --help and /opt/homebrew/bin/himalaya --help
- himalaya is a CLI to manage emails with subcommands: mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure, account
- envelope list orders envelopes by date descending, default page size is 25, supports -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, -r/--recipient, --has-attachment
- Config path overridable via -c/--config or HIMALAYA_CONFIG env var; account via -a/--account
- Command exited with code 0, no error

## Concepts
- email CLI
- himalaya
- IMAP/JMAP
- command-line interface

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
