---
type: CommandRun
title: himalaya CLI version check and envelope list
description: Ran /opt/homebrew/bin/himalaya --version and envelope list for default account
resource: agentmemory://observation/obs_mxz3m129_4b96add4b9ec
tags: ["himalaya", "email CLI client", "envelope list", "IMAP", "JMAP", "commandrun"]
timestamp: 2026-12-22T19:30:10.017993+00:00
source: agentmemory
session_id: local-89115a3b77de6cec6f21ceb90d5c21a55742924ab4e2838d715cac99e49a7f81
importance: 3
confidence: 1
---
# Summary

The agent ran the himalaya email CLI to verify the installed version and enumerate recent envelopes from the default mail account. The command succeeded, showing himalaya v2.1.0 on macOS aarch64 with SMTP/IMAP/JMAP/Gmail/MSGraph/maildir/pimdir support, and returned 15 email envelopes dated December 22, 2026 from senders such as TurboTax, Amazon, and 23andMe.

## Facts
- Command executed: /opt/homebrew/bin/himalaya --version; echo "---"; /opt/homebrew/bin/himalaya envelope list --account default --page-size 15 2&>1 | head -40
- himalaya v2.1.0 built for macos aarch64 with features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Command completed successfully (status ok, duration 1866 ms, no error)
- Listed 15 envelopes (IDs 369977-369991) from the default account dated 2026-12-22
- Sample senders include TurboTax, Amazon.com, 23andMe, Kickstargogo, The Movie Database (TMDB)

## Concepts
- himalaya
- email CLI client
- envelope list
- IMAP
- JMAP

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
