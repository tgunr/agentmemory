---
type: CommandRun
title: Filtered himalaya email envelope list by date and sender
description: Terminal command listing emails from Dec 17-20, 2026 with exclusions
resource: agentmemory://observation/obs_mxvtqtgv_95cf9f3ca18c
tags: ["himalaya CLI", "email envelope listing", "command pipeline filtering", "grep exclusion list", "commandrun"]
timestamp: 2026-12-20T12:30:38.764256+00:00
source: agentmemory
session_id: local-e7479501b4bfed684bcb06454bb1a37daeb0416beaf186a6b204c762ab41208d
importance: 5
confidence: 1
---
# Summary

Ran a himalaya CLI command to list email envelopes from the default account, filtering for messages between December 17-20, 2026, while excluding a long list of noise senders. The command extracted sender, date, and size fields and returned dozens of matching emails before output truncation. This appears to be email triage or archival review activity.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 200 piped through awk and grep
- Date filter: 2026-12-17 through 2026-12-20
- Excluded senders include Medium, Amazon, Apple, Cloudflare, Kickstarter, GoDaddy, ChatGPT-adjacent, and many others
- Output shows sender, timestamp, and size for ~50+ emails before truncation
- Notable senders: Tom Bills, USPS Informed Delivery, Tractor Supply, Costco, TurboTax, OnlyFans, ChatGPT, TP-Link, D-Wave (multiple), Tinder (multiple), Ground News, LlamaIndex, Ring Team
- Output was truncated with "[...truncated]"

## Concepts
- himalaya CLI
- email envelope listing
- command pipeline filtering
- grep exclusion list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
