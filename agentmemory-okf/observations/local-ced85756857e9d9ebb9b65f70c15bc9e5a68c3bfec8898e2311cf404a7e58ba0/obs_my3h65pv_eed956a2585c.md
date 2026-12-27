---
type: CommandRun
title: Listed emails via himalaya CLI; Bulk mailbox missing
description: terminal command enumerated default account Junk and Bulk mailboxes
resource: agentmemory://observation/obs_my3h65pv_eed956a2585c
tags: ["himalaya email CLI", "IMAP mailbox enumeration", "メールボックス一覧", "commandrun"]
timestamp: 2026-12-25T21:00:48.883138+00:00
source: agentmemory
session_id: local-ced85756857e9d9ebb9b65f70c15bc9e5a68c3bfec8898e2311cf404a7e58ba0
importance: 4
confidence: 1
---
# Summary

A shell loop used the himalaya CLI to list the 10 most recent envelopes in the default account's Junk and Bulk mailboxes. Junk returned 10 flagged messages with mixed English and Japanese subjects; Bulk does not exist on the server, producing an IMAP SELECT error. The command itself exited successfully despite the mailbox error.

## Facts
- Tool: terminal; command ran /opt/homebrew/bin/himalaya envelope list --account default for mailboxes Junk and Bulk with page-size 10
- Junk mailbox listed 10 messages (IDs 267867-267876) with subjects, senders, dates, sizes; all flagged with *
- Bulk mailbox failed: IMAP SELECT failed: NO Mailbox does not exist
- Command completed with exit_code 0, status ok, duration 2137 ms
- Himalaya is a terminal IMAP email client; account used is "default"

## Concepts
- himalaya email CLI
- IMAP mailbox enumeration
- メールボックス一覧

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
