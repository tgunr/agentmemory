---
type: CommandRun
title: Himalaya email CLI help displayed
description: Ran himalaya --help to inspect available commands and options
resource: agentmemory://observation/obs_my3f0hvo_fa6091c45628
tags: ["himalaya email CLI", "email client command line tool", "commandrun"]
timestamp: 2026-12-25T20:00:25.476354+00:00
source: agentmemory
session_id: local-d4c45d443ab5442c1e3f52a46334f3b03a2530ca264569b89c37abbc114d4839
importance: 3
confidence: 1
---
# Summary

The user inspected the himalaya email CLI help output to understand its command structure. The tool supports multiple mail protocols (IMAP, JMAP, Gmail, Microsoft Graph, Maildir, M2dir, SMTP) and interactive configuration, relevant for email integration work.

## Facts
- Command executed: cd ~; H=/opt/homebrew/bin/himalaya; $H --help 2&>1 | sed -n '1,40p'
- Tool: terminal, exit_code 0, duration 297ms, no error
- Himalaya is a CLI to manage emails; first-time setup offers account discovery from email address
- Commands include: mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure, account, completion, manual, json-schema, help
- Options include -c/--config <PATH> (env: HIMALAYA_CONFIG) and -a/--account <NAME>

## Concepts
- himalaya email CLI
- email client command line tool

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
