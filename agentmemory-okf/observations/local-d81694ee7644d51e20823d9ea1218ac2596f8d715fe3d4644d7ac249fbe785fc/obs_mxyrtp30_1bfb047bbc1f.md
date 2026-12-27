---
type: CommandRun
title: Checked himalaya email client version and envelope list
description: Ran himalaya --version and envelope list for account default
resource: agentmemory://observation/obs_mxyrtp30_1bfb047bbc1f
tags: ["himalaya email CLI", "IMAP envelope listing", "macOS aarch64", "commandrun"]
timestamp: 2026-12-22T14:00:12.348214+00:00
source: agentmemory
session_id: local-d81694ee7644d51e20823d9ea1218ac2596f8d715fe3d4644d7ac249fbe785fc
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to check the himalaya email CLI version and list recent email envelopes from the default account. The tool confirmed himalaya v2.1.0 with multiple backend features enabled and successfully retrieved 25 email headers showing subjects, senders, dates, and sizes. This matters because it verifies the email client is functional and configured with a default account containing recent mail.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macos aarch64
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Ran envelope list with account default, page-size 25, returned 25 email headers
- Most recent email ID 369952 from Tangle subject "Don't like the state of the media?" dated 2026-12-22 13:48+00:00
- Command completed successfully in 1968ms with no errors

## Concepts
- himalaya email CLI
- IMAP envelope listing
- macOS aarch64

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
