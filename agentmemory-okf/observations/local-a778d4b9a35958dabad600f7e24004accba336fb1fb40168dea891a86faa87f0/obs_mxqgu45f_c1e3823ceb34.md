---
type: CommandRun
title: Check Himalaya version and list email envelopes
description: Verifying CLI installation and inspecting email account contents
resource: agentmemory://observation/obs_mxqgu45f_c1e3823ceb34
tags: ["email client CLI", "himalaya", "envelope list", "IMAP/SMTP", "commandrun"]
timestamp: 2026-12-16T18:30:26.691444+00:00
source: agentmemory
session_id: local-a778d4b9a35958dabad600f7e24004accba336fb1fb40168dea891a86faa87f0
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to verify the installed version of the Himalaya email client and list the first 40 lines of the email envelope for the default account. This confirms the tool is functional and provides a snapshot of the current mailbox state.

## Facts
- Himalaya version is v2.1.0 with support for smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, and pimdir
- The command `himalaya envelope list --account default` was used to retrieve recent messages
- Recent email IDs include 369421, 369420, 369419, and 369418

## Concepts
- email client CLI
- himalaya
- envelope list
- IMAP/SMTP

_Importance: 2 · Confidence: 1_
