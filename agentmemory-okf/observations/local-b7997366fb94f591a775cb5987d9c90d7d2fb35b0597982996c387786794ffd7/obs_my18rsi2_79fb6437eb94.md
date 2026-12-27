---
type: CommandRun
title: himalaya v2.1.0 envelope list executed
description: Ran himalaya --version and listed the default account inbox with page-size 30
resource: agentmemory://observation/obs_my18rsi2_79fb6437eb94
tags: ["himalaya mail client", "CLI mail client", "IMAP envelope listing", "macOS aarch64 build", "cron backup notifications", "commandrun"]
timestamp: 2026-12-24T07:30:09.290270+00:00
source: agentmemory
session_id: local-b7997366fb94f591a775cb5987d9c90d7d2fb35b0597982996c387786794ffd7
importance: 2
confidence: 1
---
# Summary

A terminal check confirmed the installed mail client and enumerated recent inbox envelopes for the default account. The results show a mix of system monitoring alerts, backup cron job notifications, and routine marketing/newsletter mail. This establishes the mail tooling and inbox state for subsequent reading or filtering tasks.

## Facts
- himalaya v2.1.0 built for macOS aarch64 with features smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, and pimdir.
- Envelope listing used account default with page-size 30 and tail -40; output is a formatted table of recent mail IDs.
- Most recent messages span IDs 370111 through 370126, dated 2026-12-23 to 2026-12-24.
- Notable entries include Sanoid/Syncoid Monitoring warnings and critical issues from root, cron syncoid-runner jobs for datasets rpool/ROOT/pve-1, dpool, alpha/documentation, and beta/zips, plus marketing and newsletter emails such as ACME DOLL, Beamer for Mac, Softorino, Robinhood, and Onefinity CNC Forum.

## Concepts
- himalaya mail client
- CLI mail client
- IMAP envelope listing
- macOS aarch64 build
- cron backup notifications

_Importance: 2 · Confidence: 1_
