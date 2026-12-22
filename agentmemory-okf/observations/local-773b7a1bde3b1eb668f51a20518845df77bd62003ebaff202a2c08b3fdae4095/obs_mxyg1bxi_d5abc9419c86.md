---
type: CommandRun
title: himalaya CLI version check and envelope listing
description: Terminal command listing envelopes for default and gmail accounts
resource: agentmemory://observation/obs_mxyg1bxi_d5abc9419c86
tags: ["himalaya email CLI", "IMAP/JMAP envelope listing", "macOS homebrew package", "commandrun"]
timestamp: 2026-12-22T08:30:13.158255+00:00
source: agentmemory
session_id: local-773b7a1bde3b1eb668f51a20518845df77bd62003ebaff202a2c08b3fdae4095
importance: 4
confidence: 1
---
# Summary

A terminal command checked the himalaya email CLI version and listed recent envelopes for the default and gmail accounts. The output confirms himalaya v2.1.0 supports IMAP, JMAP, and Gmail on macOS aarch64, and retrieved approximately 20 messages from the default account spanning late December 2026, including personal, cron monitoring, and marketing emails.

## Facts
- himalaya v2.1.0 built for macos aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command ran: himalaya --version; envelope list --account default --page-size 20; envelope list --account gmail --page-size 20
- Binary path: /opt/homebrew/bin/himalaya
- Default account envelope list showed 20+ emails dated 2026-12-21 to 2026-12-22 from senders including Readwise Books, root (Sanoid/Syncoid monitoring), Harbor Freight, davec@carltontc.com cron jobs, Houston Chronicle, DIY Road Cases Store, Aikido Security
- Command duration: 2542ms, status: ok, no error
- Tool call ID: call_85648f631ba7e92bb55d4e8a; task ID: cron:4146a8cc1cca:7725a1361414414f8389eaa9ca1a0c2a

## Concepts
- himalaya email CLI
- IMAP/JMAP envelope listing
- macOS homebrew package

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
