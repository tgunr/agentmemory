---
type: CommandRun
title: Check Himalaya version and list email envelopes
description: Running terminal commands to inspect email client state
resource: agentmemory://observation/obs_mxq7ejhn_64ffb5120eec
tags: ["himalaya email client", "email envelope", "IMAP/SMTP", "CLI tool versioning", "commandrun"]
timestamp: 2026-12-16T14:06:23.531642+00:00
source: agentmemory
session_id: local-a43e3928fb63957643e7fd218d7ffc1a0f559a2489c43ae6c538cccd2316b83f
importance: 3
confidence: 1
---
# Summary

The user executed terminal commands to verify the installed version of the Himalaya email client and list the most recent email envelopes from the default account. This provides visibility into the current mailbox contents and tool configuration.

## Facts
- Himalaya version is v2.1.0 with support for smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, and maildir
- The command used: /opt/homebrew/bin/himalaya --version and /opt/homebrew/bin/himalaya envelope list --account default
- Recent emails include subjects regarding Christmas Gift Guide, syncoid-runner cron jobs, and USAA notifications

## Concepts
- himalaya email client
- email envelope
- IMAP/SMTP
- CLI tool versioning

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
