---
type: CommandRun
title: Himalaya CLI lists email envelopes for default and gmail accounts
description: Terminal command ran himalaya --version and envelope list for two accounts
resource: agentmemory://observation/obs_mxza1ktb_79bfa66b2f33
tags: ["email client CLI", "envelope listing", "himalaya", "IMAP/JMAP", "commandrun"]
timestamp: 2026-12-22T22:30:13.151904+00:00
source: agentmemory
session_id: local-3ba52f5366f25a8e09db7c54eb08562b1b2d7e72288cb8da53053092e6d9eff9
importance: 4
confidence: 1
---
# Summary

A terminal command checked the himalaya CLI version and listed recent email envelopes from both the default and gmail accounts. The default account returned 15 messages from 2026-12-22 including commercial, political, and system emails. The Gmail portion was truncated in the observed output.

## Facts
- himalaya v2.1.0 built for macos aarch64 with features smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Default account envelope list returned 15 emails dated 2026-12-22 from senders including Amazon.com, Nextdoor, Houston Chronicle, LM Studio, ROCKLER, and local cron jobs
- Gmail account envelope list command was executed but output was truncated
- Command completed in 2983ms with status ok and no error
- Task ID: cron:4146a8cc1cca:47eb6d5524c74ab3992ea2035cfe43c9

## Concepts
- email client CLI
- envelope listing
- himalaya
- IMAP/JMAP

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
