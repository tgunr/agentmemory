---
type: CommandRun
title: Himalaya email client lists envelopes from default account
description: Ran himalaya --version and envelope list on macOS aarch64
resource: agentmemory://observation/obs_my041rja_b28019fccbbd
tags: ["himalaya email client", "email envelope listing", "Proxmox syncoid cron jobs", "ZFS datasets", "commandrun"]
timestamp: 2026-12-23T12:30:10.342513+00:00
source: agentmemory
session_id: local-1bc724b707352ca927cda9634b65b3eb75254f036c790ec9e681eee6a42f7ea9
importance: 3
confidence: 1
---
# Summary

A terminal command checked the version of the himalaya email client and listed envelope headers from the default account. The client is v2.1.0 on macOS aarch64 with broad protocol support including IMAP, JMAP, Gmail, and msgraph. The inbox contains a mix of personal, commercial, and system emails, including recurring Proxmox backup cron notifications.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Build: macos aarch64, git revision unknown
- Listed 25 envelopes from account "default" including subjects from Kickstarter, Readwise, X, Houston Chronicle, and Proxmox cron jobs
- Cron emails from root@pve reference syncoid-runner datasets: alpha/data, beta/ai, alpha/sources, alpha/work, rpool/ROOT/pve-1
- Command completed in 1837ms with status ok and no error

## Concepts
- himalaya email client
- email envelope listing
- Proxmox syncoid cron jobs
- ZFS datasets

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
