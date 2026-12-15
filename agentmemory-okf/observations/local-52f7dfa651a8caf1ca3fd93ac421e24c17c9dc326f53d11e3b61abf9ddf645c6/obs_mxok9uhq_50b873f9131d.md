---
type: CommandRun
title: List email envelopes via Himalaya
description: Executing himalaya envelope list command
resource: agentmemory://observation/obs_mxok9uhq_50b873f9131d
tags: ["email client CLI", "himalaya", "IMAP envelopes", "commandrun"]
timestamp: 2026-12-15T10:31:07.166594+00:00
source: agentmemory
session_id: local-52f7dfa651a8caf1ca3fd93ac421e24c17c9dc326f53d11e3b61abf9ddf645c6
importance: 3
confidence: 1
---
# Summary

The user ran a terminal command using the Himalaya CLI to list recent email envelopes in JSON format. This provides an overview of the current mailbox state and recent communications.

## Facts
- Command used: himalaya envelope list --account default --page-size 20 --json
- Retrieved recent emails including subjects like "Deposit to Your Bank Account" and "USAA DriveSafe™ App"
- Output format is JSON containing envelope IDs, message IDs, subjects, senders, and dates

## Concepts
- email client CLI
- himalaya
- IMAP envelopes

## Files
- `none`

_Importance: 3 · Confidence: 1_
