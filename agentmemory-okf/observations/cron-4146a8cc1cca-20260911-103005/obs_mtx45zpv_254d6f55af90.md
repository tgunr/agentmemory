---
type: CommandRun
title: List email messages via Himalaya CLI
description: Extracting recent email metadata using Himalaya and Python
resource: agentmemory://observation/obs_mtx45zpv_254d6f55af90
tags: ["email client CLI", "himalaya envelope", "data parsing", "command piping", "commandrun"]
timestamp: 2026-09-11T15:31:19.678842+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_103005
importance: 2
confidence: 1
---
# Summary

The user executed a complex terminal command to list and format recent email envelopes from the 'default' Himalaya account. This provides a quick overview of recent incoming communications and transactional notifications.

## Facts
- Used 'himalaya envelope list' with JSON output
- Parsed output using a Python one-liner to format date, sender name, sender address, and subject
- Recent emails include communications from Nextdoor, Kilo Code (Stripe receipts), Ollama, xTool, and GitHub notifications
- Command was flagged for security (pipe to interpreter) but auto-approved

## Concepts
- email client CLI
- himalaya envelope
- data parsing
- command piping

_Importance: 2 · Confidence: 1_
