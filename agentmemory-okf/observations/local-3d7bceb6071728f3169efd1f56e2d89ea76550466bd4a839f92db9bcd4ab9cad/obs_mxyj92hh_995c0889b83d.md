---
type: CommandRun
title: Himalaya email client version check and envelope listing
description: Ran himalaya --version and envelope list for account default
resource: agentmemory://observation/obs_mxyj92hh_995c0889b83d
tags: ["Himalaya email client", "IMAP/JMAP email access", "envelope listing", "commandrun"]
timestamp: 2026-12-22T10:00:13.013840+00:00
source: agentmemory
session_id: local-3d7bceb6071728f3169efd1f56e2d89ea76550466bd4a839f92db9bcd4ab9cad
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command to check the Himalaya email client version and list recent email envelopes for the default account. Himalaya v2.1.0 is confirmed installed on macOS aarch64 with IMAP, JMAP, Gmail, and other backends enabled. The envelope list returned successfully, showing 25 recent emails with subjects, senders, dates, and sizes.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64, git revision unknown
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command: himalaya envelope list --account default --page-size 25 | tail -40
- Status: ok, duration 1761ms, no error
- Recent emails include Chase security alert, Readwise Books welcome, Sanoid/Syncoid monitoring, Harbor Freight deals, and PVE cron jobs

## Concepts
- Himalaya email client
- IMAP/JMAP email access
- envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
