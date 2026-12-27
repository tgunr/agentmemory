---
type: CommandRun
title: List emails via himalaya CLI
description: Terminal command listing 30 email envelopes for default account
resource: agentmemory://observation/obs_my2dhy1a_509bd863a5eb
tags: ["himalaya CLI", "email envelope listing", "IMAP email client", "JSON output parsing", "commandrun"]
timestamp: 2026-12-25T02:30:14.158462+00:00
source: agentmemory
session_id: local-e2f7fb32638cefce5aa56e74ff802c1b094c058629f098dfa78b732b247e9243
importance: 3
confidence: 1
---
# Summary

A terminal command successfully ran himalaya to list 30 email envelopes in JSON format for the default mail account, truncated to the last 6000 characters. The output contains message metadata such as subjects, sender/recipient addresses, dates, sizes, and flags for emails received on December 24, 2026, all addressed to davec@mac.com.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 30 --json 2&>1 | tail -c 6000
- Status: ok, no error, duration 1557ms
- Task ID: cron:4146a8cc1cca:60f678dbc70a494c86c065f8df7cf2a1
- Output is JSON array of email envelopes with fields: id, message-id, in-reply-to, flags, subject, from, to, date, size, has-attachment
- All visible emails are addressed to davec@mac.com and dated 2026-12-24
- Senders include Uber, Apple, Kickstarter Pledges, PlantSnap, KSGadgets, Tractor Supply Company, USAA

## Concepts
- himalaya CLI
- email envelope listing
- IMAP email client
- JSON output parsing

_Importance: 3 · Confidence: 1_
