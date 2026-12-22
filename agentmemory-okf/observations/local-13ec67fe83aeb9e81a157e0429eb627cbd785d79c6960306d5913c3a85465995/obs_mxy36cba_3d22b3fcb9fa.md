---
type: CommandRun
title: himalaya CLI version check and envelope listing
description: Ran /opt/homebrew/bin/himalaya to list envelopes for default and gmail accounts
resource: agentmemory://observation/obs_mxy36cba_3d22b3fcb9fa
tags: ["himalaya email client", "IMAP/JMAP envelope listing", "macOS aarch64", "commandrun"]
timestamp: 2026-12-22T02:30:11.926498+00:00
source: agentmemory
session_id: local-13ec67fe83aeb9e81a157e0429eb627cbd785d79c6960306d5913c3a85465995
importance: 3
confidence: 1
---
# Summary

A terminal command checked the himalaya email client version and listed email envelopes for two configured accounts (default and gmail). The default account contained a mix of system cron notifications, newsletters, order confirmations, and SEC filings from late December 2026. The operation succeeded without errors.

## Facts
- himalaya v2.1.0 installed with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64, git revision unknown
- Listed up to 40 envelopes each for accounts "default" and "gmail" using head -60
- Default account showed cron syncoid-runner jobs, D-Wave SEC filing, Houston Chronicle, Amazon orders, Prime Video, Aikido Security, and marketplace emails dated 2026-12-21 to 2026-12-22
- Command completed successfully in 2654ms, is_error: false, status: ok

## Concepts
- himalaya email client
- IMAP/JMAP envelope listing
- macOS aarch64

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
