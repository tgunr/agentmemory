---
type: CommandRun
title: List Gmail emails via himalaya CLI
description: Terminal command listing 25 envelopes from gmail account
resource: agentmemory://observation/obs_my3i7wfl_f88123dc8135
tags: ["himalaya CLI", "email client", "Gmail", "terminal command", "commandrun"]
timestamp: 2026-12-25T21:30:09.777405+00:00
source: agentmemory
session_id: local-c4d75b18de2ba0294f9093677f2bb1be146eb847018b24eb3a0a3504f2598c13
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to list the 25 most recent email envelopes from a Gmail account using the himalaya CLI client. The command completed successfully in 747ms, returning a formatted table of email metadata including subjects like "Re: Hermes Agent", security alerts, and newsletters, with some messages marked with flag asterisks. This was a read-only inbox inspection operation.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25
- Tool: terminal, status: ok, duration: 747ms, error_message: null
- Account: gmail; output shows 25 email envelopes with IDs, flags, subjects, senders, dates, and sizes
- Sample subjects include "Re: Hermes Agent", Facebook login alert, MyMiniFactory sale, VEVOR winter roads, Quora question, Aquamacs 4.0 beta
- Several emails are flagged with asterisk (*) in the FLAGS column
- Dates are primarily 2026-12-25 across multiple timezones (-06:00, -08:00, +00:00, -05:00)

## Concepts
- himalaya CLI
- email client
- Gmail
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
