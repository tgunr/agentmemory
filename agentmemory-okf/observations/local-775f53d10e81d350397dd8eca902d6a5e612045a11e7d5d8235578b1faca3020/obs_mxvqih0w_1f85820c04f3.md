---
type: CommandRun
title: himalaya version check and envelope list
description: Ran /opt/homebrew/bin/himalaya --version and envelope list for default account
resource: agentmemory://observation/obs_mxvqih0w_1f85820c04f3
tags: ["himalaya email client", "IMAP envelope listing", "mail CLI", "commandrun"]
timestamp: 2026-12-20T11:00:10.543677+00:00
source: agentmemory
session_id: local-775f53d10e81d350397dd8eca902d6a5e612045a11e7d5d8235578b1faca3020
importance: 3
confidence: 1
---
# Summary

The user ran himalaya to verify the version and list recent email envelopes from the default account. The tool is v2.1.0 on macOS aarch64 with broad protocol support, and the command returned a table of recent messages including cron syncoid-runner notifications and various commercial emails.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macOS aarch64; features include smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Listed envelopes for account "default" with page-size 25
- Output includes email IDs, subjects, senders (e.g., davec@carltontc.com, Amazon.com, Apple, Cloudflare), dates, and sizes

## Concepts
- himalaya email client
- IMAP envelope listing
- mail CLI

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
