---
type: CommandRun
title: Himalaya email CLI lists gmail inbox but fails unseen search
description: Terminal executed himalaya envelope list and search commands
resource: agentmemory://observation/obs_mxxo6e38_9987c9ee97e6
tags: ["himalaya CLI", "email envelope search", "IMAP envelope listing", "command-line email client", "commandrun"]
timestamp: 2026-12-21T19:30:19.988692+00:00
source: agentmemory
session_id: local-30b78680494afdfdbd58c54a9366622ccef3f5d3b437d0413740a125d35afc2f
importance: 5
confidence: 1
---
# Summary

The terminal ran a himalaya CLI command to list recent emails from the gmail account and search for unseen emails in the default account. The envelope list succeeded showing 15 messages, but the envelope search failed because `--filter not seen` is invalid syntax; himalaya expects filter keywords directly without the `--filter` prefix.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15 followed by himalaya envelope search --account default --filter not seen --page-size 30
- First command succeeded, listing 15 gmail emails including subjects like "Re: Hermes Agent", Google AI Studio, Nextdoor, Link, and Google Payments
- Second command failed with error: cannot parse search emails query `--filter not seen --page-size 30`
- Error suggests valid filter keywords: not, date, after, from, to, subject, body, flag, or nested filter
- Duration: 2459ms, overall exit code: 0, no secrets exposed

## Concepts
- himalaya CLI
- email envelope search
- IMAP envelope listing
- command-line email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
