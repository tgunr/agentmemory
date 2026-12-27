---
type: CommandRun
title: Himalaya email CLI version check and envelope listing
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_mxzc6o3z_a3a533f0275a
tags: ["himalaya email CLI", "command line email client", "IMAP/JMAP email protocol", "commandrun"]
timestamp: 2026-12-22T23:30:09.935906+00:00
source: agentmemory
session_id: local-d8ee819fc1fb27e86abce44d312a8c85bcae1395aa09017caac238d615eb8b79
importance: 3
confidence: 1
---
# Summary

The terminal ran a himalaya CLI command to display the version and list email envelopes. Himalaya v2.1.0 is installed via Homebrew on macOS aarch64 with support for SMTP, IMAP, JMAP, Gmail, Microsoft Graph, and Maildir protocols. The command successfully retrieved 20 emails from the default account dated 2026-12-22, primarily showing cron job notifications and commercial messages.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macOS aarch64
- Build features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Listed 20 email envelopes from default account, IDs 370009 through 369993
- Most recent email (ID 370009) is Cron <root@pve> syncoid-runner from davec@carltontc.com at 2026-12-22 17:00-06:00
- Command completed successfully with no errors in 1480ms

## Concepts
- himalaya email CLI
- command line email client
- IMAP/JMAP email protocol

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
