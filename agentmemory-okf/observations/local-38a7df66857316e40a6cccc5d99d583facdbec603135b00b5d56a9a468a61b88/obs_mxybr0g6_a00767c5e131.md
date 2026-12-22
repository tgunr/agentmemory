---
type: CommandRun
title: Himalaya version check and hermes scratch directory listing
description: Terminal command executed: himalaya --version; ls ~/.hermes/cache/scratch; date
resource: agentmemory://observation/obs_mxybr0g6_a00767c5e131
tags: ["himalaya", "email client", "IMAP", "SMTP", "macos aarch64", "hermes cache", "commandrun"]
timestamp: 2026-12-22T06:30:13.254962+00:00
source: agentmemory
session_id: local-38a7df66857316e40a6cccc5d99d583facdbec603135b00b5d56a9a468a61b88
importance: 3
confidence: 1
---
# Summary

A terminal command checked the version of the himalaya email client and listed the hermes cache scratch directory. The output confirms himalaya v2.1.0 is built for macos aarch64 with broad protocol support including IMAP, SMTP, JMAP, and Gmail. The scratch directory contains envidx.sqlite, indicating the hermes mail indexer cache is active.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Build platform: macos aarch64
- ~/.hermes/cache/scratch contains envidx.sqlite
- Command completed successfully with exit code 0 in 1246 ms
- Task ID: cron:4146a8cc1cca:1ea317e05cab4a87ace5f0562377fc68

## Concepts
- himalaya
- email client
- IMAP
- SMTP
- macos aarch64
- hermes cache

## Files
- `/opt/homebrew/bin/himalaya`
- `~/.hermes/cache/scratch/envidx.sqlite`

_Importance: 3 · Confidence: 1_
