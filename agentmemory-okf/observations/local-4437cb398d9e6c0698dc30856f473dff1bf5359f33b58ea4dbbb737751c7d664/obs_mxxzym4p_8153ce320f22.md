---
type: CommandRun
title: Himalaya email client version check and envelope list
description: Ran himalaya --version and envelope list on default account
resource: agentmemory://observation/obs_mxxzym4p_8153ce320f22
tags: ["Himalaya email client", "IMAP envelope listing", "cron job email", "macOS aarch64", "commandrun"]
timestamp: 2026-12-22T01:00:12.553035+00:00
source: agentmemory
session_id: local-4437cb398d9e6c0698dc30856f473dff1bf5359f33b58ea4dbbb737751c7d664
importance: 3
confidence: 1
---
# Summary

Executed a terminal command to verify the Himalaya email client version and list recent email envelopes from the default account. The client is v2.1.0 on macOS aarch64 with multiple protocol backends enabled. The envelope list returned 25 messages spanning various senders including security digests, shopping notifications, and cron job reports.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64, features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Listed 25 envelopes from account "default" using page-size 25
- Emails include D-Wave SEC filing, Houston Chronicle, Amazon, FedEx, Prime Video, and cron syncoid-runner notices from root@pve
- Command completed successfully in 2072ms with no error
- Task ID: cron:4146a8cc1cca:7576fafaf7e54c3da18c915e3aec4818

## Concepts
- Himalaya email client
- IMAP envelope listing
- cron job email
- macOS aarch64

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
