---
type: CommandRun
title: himalaya envelope list via terminal
description: Listed 25 recent emails from default account using himalaya CLI
resource: agentmemory://observation/obs_my22s4fw_5fa3e96fac19
tags: ["himalaya CLI", "email envelope list", "terminal command", "IMAP client", "commandrun"]
timestamp: 2026-12-24T21:30:13.244089+00:00
source: agentmemory
session_id: local-7e28686b95292eae7dd4ef05982f6e9b4c6106bac2b7cb7ebfe716d6e9fe785d
importance: 3
confidence: 1
---
# Summary

The terminal executed himalaya to list 25 recent emails from the default account. The command completed successfully in 996ms and returned a formatted table of email metadata including subjects, senders, timestamps, and sizes, with output piped through head -60. Output was truncated in the observation but showed recent emails dated 2026-12-24.

## Facts
- Command: cd ~; /opt/homebrew/bin/himalaya envelope list --account default --page-size 25 2&>1 | head -60
- Tool: terminal, duration 996 ms, status ok, no error
- Tool call ID: call_7d17868a786c853dba41c9ca
- Task ID: cron:4146a8cc1cca:854f4ef05464483fb010f34cb3e1a13a
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Senders included Etsy Sellers, Apple, Polymaker, Uber, Kickstarter Pledges, PlantSnap, KSGadgets, Tractor Supply Company, USAA, Nextdoor, Robinhood, PayPal, Houston Chronicle, Instagram, Dental Care
- Dates ranged from 2026-12-24 10:01-08:00 to 2026-12-24 21:10+00:00

## Concepts
- himalaya CLI
- email envelope list
- terminal command
- IMAP client

_Importance: 3 · Confidence: 1_
