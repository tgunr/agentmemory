---
type: CommandRun
title: List email envelopes via Himalaya
description: Executing a Python script to fetch and parse email envelopes
resource: agentmemory://observation/obs_mxnywous_a3f3c7377f91
tags: ["CLI email client", "himalaya", "email envelope parsing", "IMAP flags", "commandrun"]
timestamp: 2026-12-15T00:33:01.396542+00:00
source: agentmemory
session_id: local-63ef0e08c64efce856783310363a6b6ed2855b0b4c19d5146dffdd0408066ed2
importance: 3
confidence: 1
---
# Summary

A Python script was executed via the terminal to list recent email envelopes from multiple accounts using the Himalaya CLI. This provides a summary of sender, subject, date, and read status for the most recent messages.

## Facts
- Used the 'himalaya' CLI tool to fetch email envelopes in JSON format.
- Queried two accounts: 'default' and 'gmail'.
- 'default' account returned 75 envelopes.
- The script parses flags to determine if an email is 'UNREAD' or 'seen'.

## Concepts
- CLI email client
- himalaya
- email envelope parsing
- IMAP flags

## Files
- `himalaya`

_Importance: 3 · Confidence: 1_
