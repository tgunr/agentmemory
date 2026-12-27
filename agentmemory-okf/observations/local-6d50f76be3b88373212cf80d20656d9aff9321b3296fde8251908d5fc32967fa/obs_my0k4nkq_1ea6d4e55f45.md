---
type: CommandRun
title: List recent email envelopes for 2026-12-22/23
description: himalaya envelope list filtered to last two days
resource: agentmemory://observation/obs_my0k4nkq_1ea6d4e55f45
tags: ["email listing", "himalaya CLI", "commandrun"]
timestamp: 2026-12-23T20:00:19.034788+00:00
source: agentmemory
session_id: local-6d50f76be3b88373212cf80d20656d9aff9321b3296fde8251908d5fc32967fa
importance: 2
confidence: 1
---
# Summary

Ran himalaya to fetch recent email envelopes for Dec 22-23, 2026. Returned a mix of marketing/newsletter and transactional messages; full listing was truncated so only the first ~18 entries are captured.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 80, grepped for 2026-12-2[23], head -60
- Status ok, duration ~1462ms, no error
- Visible envelope IDs range 370081-370098, all dated 2026-12-23 with various senders (Kickstarter, PlantSnap, TurboTax, Amazon, ecobee, AAA, etc.)
- Output truncated beyond first ~18 entries

## Concepts
- email listing
- himalaya CLI

_Importance: 2 · Confidence: 1_
