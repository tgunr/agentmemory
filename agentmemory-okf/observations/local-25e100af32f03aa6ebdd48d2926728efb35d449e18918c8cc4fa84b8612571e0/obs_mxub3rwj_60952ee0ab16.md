---
type: CommandRun
title: himalaya version and account list checked
description: cron task executed terminal command to inspect email client configuration
resource: agentmemory://observation/obs_mxub3rwj_60952ee0ab16
tags: ["himalaya email client", "IMAP SMTP account configuration", "email client setup", "commandrun"]
timestamp: 2026-12-19T11:01:04.387167+00:00
source: agentmemory
session_id: local-25e100af32f03aa6ebdd48d2926728efb35d449e18918c8cc4fa84b8612571e0
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya --version and himalaya account list to verify the email client installation and configured accounts. The output confirms himalaya v2.1.0 with multiple backend support and two accounts (default and gmail), both using IMAP and SMTP, with default marked as the default account. This matters for understanding the email infrastructure available to the agent.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Compiled backends: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64, git revision unknown
- Two accounts configured: default (imap, smtp, default=yes) and gmail (imap, smtp)
- Command exit code: 0, no errors

## Concepts
- himalaya email client
- IMAP SMTP account configuration
- email client setup

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
