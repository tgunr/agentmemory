---
type: CommandRun
title: Checked himalaya email client version and envelope list
description: Ran terminal command to query himalaya v2.1.0 and list envelopes for default and gmail accounts
resource: agentmemory://observation/obs_mxwxdreb_b4a0cd19d5c3
tags: ["himalaya email client", "IMAP envelope listing", "macOS Homebrew package", "commandrun"]
timestamp: 2026-12-21T07:00:14.195146+00:00
source: agentmemory
session_id: local-ba93f8c4ee7a218b47b0d8591fb82f4d8adf47a7e1c7804ee5a0ab4aba47f11b
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to verify the himalaya email client installation and inspect email envelopes. The tool confirmed himalaya v2.1.0 with broad protocol support and listed recent emails from the default account. This establishes the email client environment and available accounts for further automation.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macOS aarch64
- Features compiled: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Default account envelope list returned 25+ emails including Sanoid/Syncoid monitoring, Harbor Freight, FedEx, cron jobs, IMDb
- Command included envelope list for gmail account but output was truncated before Gmail section
- Task ID: cron:4146a8cc1cca:cfdd3465e78d4c13b8a75c41012f3e92
- Command completed successfully with no error

## Concepts
- himalaya email client
- IMAP envelope listing
- macOS Homebrew package

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
