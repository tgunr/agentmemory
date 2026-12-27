---
type: CommandRun
title: himalaya v2.1.0 version check and iCloud email envelope list
description: Terminal command listing default account emails via himalaya CLI
resource: agentmemory://observation/obs_my2xuvwp_ae8f157aeec4
tags: ["himalaya email client", "IMAP/JMAP email access", "iCloud mail account", "terminal command execution", "commandrun"]
timestamp: 2026-12-25T12:00:10.249587+00:00
source: agentmemory
session_id: local-af7e21cd21c69d9432febb5b14f16f387d15a78e933d69db4b5cc9b0dd33e748
importance: 3
confidence: 1
---
# Summary

A terminal command checked the himalaya email client version and listed the most recent 25 email envelopes from the default iCloud account. The output confirms himalaya v2.1.0 with IMAP, JMAP, SMTP, and multiple backend/storage feature flags enabled on macOS aarch64. The inbox contains a mix of personal, cron monitoring, and marketing emails dated around December 24-25, 2026.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64, git revision unknown
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Default account is iCloud
- Listed 25 most recent envelopes from default account
- Visible senders include Internxt, root@pve cron jobs, USAA, Instagram, ConservativeSense.com, Houston Chronicle, ROCKLER

## Concepts
- himalaya email client
- IMAP/JMAP email access
- iCloud mail account
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
