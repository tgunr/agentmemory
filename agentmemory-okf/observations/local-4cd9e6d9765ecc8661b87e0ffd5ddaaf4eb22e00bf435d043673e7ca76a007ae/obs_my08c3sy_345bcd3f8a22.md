---
type: CommandRun
title: himalaya version check and email envelope list
description: Terminal command listing himalaya v2.1.0 features and recent emails
resource: agentmemory://observation/obs_my08c3sy_345bcd3f8a22
tags: ["himalaya email client", "CLI email management", "IMAP/JMAP", "メールクライアント", "commandrun"]
timestamp: 2026-12-23T14:30:11.266159+00:00
source: agentmemory
session_id: local-4cd9e6d9765ecc8661b87e0ffd5ddaaf4eb22e00bf435d043673e7ca76a007ae
importance: 3
confidence: 1
---
# Summary

A terminal command was run to check the himalaya email client version and list the default account envelope. The output confirms himalaya v2.1.0 is installed on macOS aarch64 with multiple protocol backends enabled, and displays a table of recent email messages with IDs, subjects, senders, dates, and sizes.

## Facts
- Command executed: /opt/homebrew/bin/himalaya --version; envelope list --account default --page-size 25
- himalaya version: v2.1.0, build: macos aarch64
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command duration: 3356 ms, status: ok, no error
- Task ID: cron:4146a8cc1cca:9b23e0b5936649a7840d8d765533d95a
- Recent emails listed include subjects from Bill O'Reilly, Harbor Freight, Robinhood, USPS, X, SiriusXM, and cron jobs
- Email dates range from 2026-12-23 07:43-06:00 to 2026-12-23 15:01+01:00

## Concepts
- himalaya email client
- CLI email management
- IMAP/JMAP
- メールクライアント

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
