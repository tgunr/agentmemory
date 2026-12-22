---
type: CommandRun
title: himalaya email client version check and envelope list
description: Terminal command executed via post_tool_call hook
resource: agentmemory://observation/obs_mxw4g1vg_204f1693ee01
tags: ["himalaya", "email client", "IMAP", "command line interface", "commandrun"]
timestamp: 2026-12-20T17:30:12.220528+00:00
source: agentmemory
session_id: local-b0d5250a966c2cdf2b175df26dca6ae6215701465f14683da16b976e22e8e099
importance: 3
confidence: 1
---
# Summary

The terminal tool ran a himalaya command to check the version and list 5 email envelopes from the default account. The command completed successfully in 1921ms, showing recent emails from senders including Atomm, Bill O'Reilly, Klarna, Nextdoor, and EasyBacker dated 2026-12-20. This confirms the himalaya email client is operational with multiple backend protocols enabled.

## Facts
- himalaya v2.1.0 built on macos aarch64 with smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir support
- Command listed 5 recent email envelopes from the default account with exit code 0
- Most recent email: "Your 3D design could win an xTool M2" from Atomm at 2026-12-20 17:07+00:00, 33.82 KiB
- Other emails from Bill O'Reilly, Klarna, Trending on Nextdoor, and EasyBacker on 2026-12-20
- Task ID: cron:4146a8cc1cca:b57c760355074883adfd4e4d996eda90, duration 1921ms

## Concepts
- himalaya
- email client
- IMAP
- command line interface

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
