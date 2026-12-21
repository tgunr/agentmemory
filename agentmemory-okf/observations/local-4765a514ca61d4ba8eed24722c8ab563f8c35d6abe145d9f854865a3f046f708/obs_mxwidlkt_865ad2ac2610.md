---
type: CommandRun
title: Himalaya email client version check and envelope listing
description: Terminal command executed on macos aarch64
resource: agentmemory://observation/obs_mxwidlkt_865ad2ac2610
tags: ["Himalaya email client", "IMAP", "cron jobs", "syncoid-runner", "ZFS dataset backup", "commandrun"]
timestamp: 2026-12-21T00:00:12.413479+00:00
source: agentmemory
session_id: local-4765a514ca61d4ba8eed24722c8ab563f8c35d6abe145d9f854865a3f046f708
importance: 3
confidence: 1
---
# Summary

A terminal command was run to check the Himalaya email client version and list the 5 most recent envelopes from the default account. Himalaya v2.1.0 is installed on macos aarch64 with broad protocol support including IMAP, SMTP, JMAP, and Gmail. The listed envelopes include automated cron notifications about syncoid-runner ZFS dataset operations and one personal email about brush material.

## Facts
- Himalaya email client v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Build: macos aarch64, git revision unknown
- Listed 5 envelopes from default account using --page-size 5
- Email IDs 369815-369819, mostly cron jobs from davec@carltontc.com about syncoid-runner datasets
- One email from PwnCNC with subject "Hi Dave, share your thoughts about Brush Material (By the linear inch)"
- Command completed successfully with exit_code 0

## Concepts
- Himalaya email client
- IMAP
- cron jobs
- syncoid-runner
- ZFS dataset backup

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
