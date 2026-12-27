---
type: CommandRun
title: Himalaya CLI v2.1.0 lists default account emails
description: Terminal command ran himalaya --version and envelope list for account default
resource: agentmemory://observation/obs_mxzxm9z6_af34daa1b5fd
tags: ["himalaya email CLI", "IMAP", "JMAP", "envelope list", "commandrun"]
timestamp: 2026-12-23T09:30:10.050266+00:00
source: agentmemory
session_id: local-2210934a8cd1dfa88628362acd5a31317ba52844e0aab50c2003c3234c95c77d
importance: 3
confidence: 1
---
# Summary

A terminal command checked the himalaya version and listed the first 20 email envelopes from the default account. The CLI is v2.1.0 with broad protocol support including IMAP, JMAP, and Gmail. The output shows recent emails dated December 22-23, 2026 from personal, financial, and system cron sources.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macos aarch64
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 20 2&>1 | head -40
- Listed email envelopes with IDs from 370024 down to 370009 and beyond
- Sample senders include Harvey Tools, USAA, Fidelity Investments, Polymaker, root, Harbor Freight, Bill O'Reilly, davec@carltontc.com, Smithery, Klarna
- Command completed successfully in 1495ms with no error

## Concepts
- himalaya email CLI
- IMAP
- JMAP
- envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
