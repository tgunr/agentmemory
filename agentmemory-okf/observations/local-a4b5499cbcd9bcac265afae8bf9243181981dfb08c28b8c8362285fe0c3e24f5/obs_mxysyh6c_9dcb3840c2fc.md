---
type: CommandRun
title: Himalaya searches Gmail spam folder for recent emails
description: Searched Gmail [Gmail]/Spam for messages after 2026-12-20 using Himalaya CLI
resource: agentmemory://observation/obs_mxysyh6c_9dcb3840c2fc
tags: ["Himalaya email CLI", "Gmail spam folder search", "IMAP envelope search", "commandrun"]
timestamp: 2026-12-22T14:31:54.996882+00:00
source: agentmemory
session_id: local-a4b5499cbcd9bcac265afae8bf9243181981dfb08c28b8c8362285fe0c3e24f5
importance: 4
confidence: 1
---
# Summary

Ran a Himalaya CLI envelope search against the Gmail spam folder for messages after 2026-12-20. The command completed successfully with exit code 0 and returned 15 spam-flagged messages, including promotional emails, debt relief solicitations, loan offers, order summaries, and a DMARC aggregate report from google.com.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope search --account gmail -m "[Gmail]/Spam" --page-size 40 "after 2026-12-20"
- Status: ok, exit_code: 0, duration: 845ms
- Returned 15 emails (IDs 52315-52328) from Gmail Spam folder after 2026-12-20
- All messages carry the * spam flag
- Sample subjects: Jobs per day, Amazon Order Summary AMZ-2026-779, Plex holiday deals, Candy AI, Infuse Holiday Giveaway, Debt relief offers, SpeedyLoan, Google Cloud paid account upgrade, google.com DMARC report
- Date range: 2026-12-20 15:59-08:00 to 2026-12-22 14:04+00:00

## Concepts
- Himalaya email CLI
- Gmail spam folder search
- IMAP envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
