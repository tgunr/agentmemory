---
type: CommandRun
title: Himalaya email client lists recent envelopes via terminal
description: Ran himalaya --version and envelope list for default account
resource: agentmemory://observation/obs_mxxsgjw9_92954515f68c
tags: ["Himalaya email client CLI", "email envelope listing", "cron syncoid ZFS replication", "macOS Homebrew", "commandrun"]
timestamp: 2026-12-21T21:30:12.537160+00:00
source: agentmemory
session_id: local-b723abf30f247e1942fec4ab98362521c3597331d5f017c9c38df4ac35144b74
importance: 5
confidence: 1
---
# Summary

A terminal command checked the himalaya email client version and listed the 25 most recent email envelopes from the default account. The output confirms himalaya v2.1.0 with multi-protocol support on macOS aarch64, and shows inbox contents including e-commerce notifications and ZFS replication cron job alerts from syncoid-runner.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macOS aarch64
- Build features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Command: himalaya envelope list --account default --page-size 25 | tail -40
- Exit status: ok, no error, duration 1911ms
- Recent emails include Amazon order notifications, FedEx shipment, and cron syncoid-runner reports for datasets alpha/www and beta/3cl
- Task ID: cron:4146a8cc1cca:6516e5d21b29449a8ccc25248cef18ad

## Concepts
- Himalaya email client CLI
- email envelope listing
- cron syncoid ZFS replication
- macOS Homebrew

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
