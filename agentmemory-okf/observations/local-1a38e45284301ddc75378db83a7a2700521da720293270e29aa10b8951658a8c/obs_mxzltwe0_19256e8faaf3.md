---
type: CommandRun
title: Himalaya email client version check and envelope list
description: Ran himalaya --version and envelope list via terminal
resource: agentmemory://observation/obs_mxzltwe0_19256e8faaf3
tags: ["Himalaya email client", "IMAP/JMAP email access", "syncoid-runner ZFS backup cron", "envelope list", "commandrun"]
timestamp: 2026-12-23T04:00:10.296691+00:00
source: agentmemory
session_id: local-1a38e45284301ddc75378db83a7a2700521da720293270e29aa10b8951658a8c
importance: 4
confidence: 1
---
# Summary

Ran the himalaya email CLI to check version and list recent envelopes. The tool confirmed version 2.1.0 with multiple protocol backends and displayed 10 emails, mostly automated cron backup reports from a Proxmox VE host using syncoid-runner, plus a few personal/marketing messages. This verifies the email client is functional and connected to an account.

## Facts
- Himalaya v2.1.0 installed on macOS aarch64 via Homebrew
- Build features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Listed 10 recent email envelopes from default account
- Most emails are cron backup notifications from syncoid-runner for ZFS datasets (rpool/ROOT/pve-1, dpool, alpha/music, beta/zips, alpha/documentation)
- Command completed successfully with exit code 0 in 1432ms

## Concepts
- Himalaya email client
- IMAP/JMAP email access
- syncoid-runner ZFS backup cron
- envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
