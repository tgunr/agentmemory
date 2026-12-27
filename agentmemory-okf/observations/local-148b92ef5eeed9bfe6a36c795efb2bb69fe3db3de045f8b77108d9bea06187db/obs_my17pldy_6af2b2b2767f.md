---
type: CommandRun
title: Himalaya Gmail Junk/Spam mailbox check
description: Cron task listing Junk and Spam folders for the Gmail account
resource: agentmemory://observation/obs_my17pldy_6af2b2b2767f
tags: ["himalaya CLI", "IMAP mailbox enumeration", "Gmail", "Junk and Spam folders", "commandrun"]
timestamp: 2026-12-24T07:00:27.142890+00:00
source: agentmemory
session_id: local-148b92ef5eeed9bfe6a36c795efb2bb69fe3db3de045f8b77108d9bea06187db
importance: 2
confidence: 1
---
# Summary

Ran a himalaya envelope list for the Gmail account, checking the Junk and Spam mailboxes. Junk was empty, while Spam does not exist as an IMAP mailbox. The command still exited 0 because of piping, so the failure was only visible in the output.

## Facts
- Junk mailbox for account gmail returned an empty table (no envelopes)
- Spam mailbox failed with: Error: IMAP SELECT failed: NO Unknown Mailbox: Spam (Failure)
- Himalaya CLI used is /opt/homebrew/bin/himalaya with --page-size 8
- Command exit code was 0 despite the Spam error because output was piped through tail and echo
- Tool reported status ok with no error_message

## Concepts
- himalaya CLI
- IMAP mailbox enumeration
- Gmail
- Junk and Spam folders

_Importance: 2 · Confidence: 1_
