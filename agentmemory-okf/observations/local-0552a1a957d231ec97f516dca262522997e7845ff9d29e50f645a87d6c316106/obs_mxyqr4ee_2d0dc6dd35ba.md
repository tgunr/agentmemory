---
type: CommandRun
title: Listed email envelopes using himalaya CLI
description: Ran himalaya v2.1.0 envelope list for default account
resource: agentmemory://observation/obs_mxyqr4ee_2d0dc6dd35ba
tags: ["himalaya email client", "IMAP/JMAP email access", "CLI email envelope listing", "commandrun"]
timestamp: 2026-12-22T13:30:12.614266+00:00
source: agentmemory
session_id: local-0552a1a957d231ec97f516dca262522997e7845ff9d29e50f645a87d6c316106
importance: 3
confidence: 1
---
# Summary

The agent ran the himalaya email client CLI to check its version and list recent email envelopes from the default account. The output showed version v2.1.0 built for macOS aarch64 with multiple backend features enabled, followed by a table of approximately 25 emails with IDs, subjects, senders, dates, and sizes. This confirms himalaya is installed and functional for email access in this environment.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya --version and envelope list
- himalaya version v2.1.0 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64, git revision unknown
- Account: default, page-size 25, displayed first ~25 envelopes
- Sample emails included subjects from Robinhood, TuneFab, Readwise, D-Wave, USAA, Medium, Tractor Supply
- Command completed successfully (status: ok, duration 2319ms, no error)

## Concepts
- himalaya email client
- IMAP/JMAP email access
- CLI email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
