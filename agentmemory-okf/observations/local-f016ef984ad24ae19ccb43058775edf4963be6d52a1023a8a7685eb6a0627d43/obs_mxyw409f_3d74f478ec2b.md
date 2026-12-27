---
type: CommandRun
title: himalaya email client version and envelope list
description: Ran /opt/homebrew/bin/himalaya --version and envelope list for account default
resource: agentmemory://observation/obs_mxyw409f_3d74f478ec2b
tags: ["himalaya email client", "envelope list", "IMAP/JMAP/SMTP email protocols", "macOS terminal command", "commandrun"]
timestamp: 2026-12-22T16:00:11.859076+00:00
source: agentmemory
session_id: local-f016ef984ad24ae19ccb43058775edf4963be6d52a1023a8a7685eb6a0627d43
importance: 3
confidence: 1
---
# Summary

The terminal command ran himalaya --version followed by himalaya envelope list --account default --page-size 5. Himalaya v2.1.0 is installed on macOS aarch64 with SMTP, IMAP, JMAP, Gmail, maildir and other backends. The envelope list retrieved 5 recent emails from the default account, all dated 2026-12-22.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macOS aarch64
- Build features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Listed 5 recent envelopes from account default with page-size 5
- Command completed successfully with exit_code 0 in 2247ms
- Most recent email: ID 369971 from Bill O'Reilly dated 2026-12-22 15:50+00:00

## Concepts
- himalaya email client
- envelope list
- IMAP/JMAP/SMTP email protocols
- macOS terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
