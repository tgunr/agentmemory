---
type: CommandRun
title: Gmail IMAP login test failed with invalid credentials
description: Python imaplib SSL login against imap.gmail.com:993 returned AUTHENTICATIONFAILED
resource: agentmemory://observation/obs_mx7fxrn1_df20bbf32edd
tags: ["IMAP authentication", "Gmail IMAP", "imaplib SSL", "AUTHENTICATIONFAILED", "credential rotation", "cron scheduled task", "commandrun"]
timestamp: 2026-12-03T10:57:40.141440+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 5
confidence: 1
---
# Summary

A diagnostic script attempted to authenticate to Gmail's IMAP server over SSL and was rejected with AUTHENTICATIONFAILED (invalid credentials). The failure is contained (exception caught, exit code 0) but blocks any IMAP-based mail workflow, suggesting the app password is revoked/incorrect or IMAP is disabled for the account. Credentials should be rotated rather than hardcoded in the command line.

## Facts
- Ran a python3 -c script using imaplib.IMAP4_SSL('imap.gmail.com', 993, timeout=30) with a 60s command timeout
- Login attempt used a Gmail account credential (redacted) with an app-password-style string
- Server returned: LOGIN FAILED: error [AUTHENTICATIONFAILED] Invalid credentials (Failure)
- Process exit_code was 0 because the exception was caught and printed; is_error was false
- Tool call duration was 438ms
- Invoked from a cron task (task_id cron:4146a8cc1cca:...) via the post_tool_call hook

## Concepts
- IMAP authentication
- Gmail IMAP
- imaplib SSL
- AUTHENTICATIONFAILED
- credential rotation
- cron scheduled task

_Importance: 5 · Confidence: 1_
