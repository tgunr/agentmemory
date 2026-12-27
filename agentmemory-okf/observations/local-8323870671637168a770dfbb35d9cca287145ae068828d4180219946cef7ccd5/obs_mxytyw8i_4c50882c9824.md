---
type: CommandRun
title: Himalaya version check via terminal
description: Ran /opt/homebrew/bin/himalaya --version and date
resource: agentmemory://observation/obs_mxytyw8i_4c50882c9824
tags: ["terminal command execution", "himalaya email client", "version check", "commandrun"]
timestamp: 2026-12-22T15:00:14.130727+00:00
source: agentmemory
session_id: local-8323870671637168a770dfbb35d9cca287145ae068828d4180219946cef7ccd5
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to verify the installed version of the himalaya email client and print the current date. Himalaya v2.1.0 is present on macOS aarch64 with multiple protocols and backends enabled (SMTP, IMAP, JMAP, Gmail, msgraph, maildir, etc.). The command completed successfully with exit code 0 and no errors.

## Facts
- Tool: terminal; command: /opt/homebrew/bin/himalaya --version; echo "---"; date
- Himalaya v2.1.0 installed with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64; git: unknown
- Command exit code: 0, no error, duration 1120ms
- System date: Tue Dec 22 09:00:14 CST 2026
- Task ID: cron:4146a8cc1cca:88cbcdc12ecf4f66a67b4fa9a6a91696

## Concepts
- terminal command execution
- himalaya email client
- version check

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
