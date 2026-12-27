---
type: CommandRun
title: himalaya email client version check and envelope listing
description: Cron task executed terminal command to inspect email via himalaya CLI
resource: agentmemory://observation/obs_my25zt5l_bd6c527095a1
tags: ["himalaya email CLI", "IMAP envelope listing", "cron automation", "email client", "commandrun"]
timestamp: 2026-12-24T23:00:10.713323+00:00
source: agentmemory
session_id: local-e224578170defd718e506661af934e80b69804df112092706ef0481950970a23
importance: 4
confidence: 1
---
# Summary

A cron-triggered terminal command verified the himalaya email CLI version and listed the 15 most recent email envelopes from the default account. The output confirms himalaya v2.1.0 is installed on macOS aarch64 with broad protocol support including IMAP, JMAP, and Gmail. The command succeeded, surfacing recent emails from senders like Apple, Uber, Etsy, and various cron/system notifications dated 2026-12-24.

## Facts
- Tool: terminal; command: /opt/homebrew/bin/himalaya --version followed by envelope list --account default --page-size 15
- himalaya v2.1.0 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64; git revision unknown
- Command completed successfully in 1811ms with exit code 0
- 15 email envelopes listed; most recent from 2026-12-24 22:46+00:00 (Schlotsky's employee notification)
- Task ID: cron:4146a8cc1cca:d2c25aedc1334dfe97f4ef2a16c26cba

## Concepts
- himalaya email CLI
- IMAP envelope listing
- cron automation
- email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
