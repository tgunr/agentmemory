---
type: CommandRun
title: Email envelope inspection of hm JSON files
description: Terminal python3 command filtering and printing email headers
resource: agentmemory://observation/obs_my22sznp_df3a9969bc02
tags: ["email envelope filtering", "JSON parsing", "cron monitoring", "syncoid alerts", "commandrun"]
timestamp: 2026-12-24T21:30:53.701259+00:00
source: agentmemory
session_id: local-7e28686b95292eae7dd4ef05982f6e9b4c6106bac2b7cb7ebfe716d6e9fe785d
importance: 4
confidence: 1
---
# Summary

A terminal command ran a Python script to inspect email envelopes from two JSON files, filtering out automated and marketing senders and printing relevant headers for the default account. The command completed successfully in 670ms, surfacing personal and system emails including syncoid monitoring alerts, Apple account notifications, and retail deals.

## Facts
- Command executed via python3 heredoc in /tmp, duration 670ms, status ok, no error
- Read /tmp/hm-default.json and /tmp/hm-gmail.json "envelopes" arrays for accounts "default" and "gmail"
- Filtered out senders matching skip list: no-reply, noreply, newsletter, marketing, info@, hello@, support@, notifications@, updates@, email@, news@, donotreply, do-not-reply, verify@, service@, team@, curation@, daily@, stories-recap, alerts@
- Printed date[:16], id, subject[:80], and lowercased from emails for the default account
- Output included syncoid cron alerts (davec@carltontc.com), Apple no_reply@email.apple.com messages, Oral-B iO10 VIP pick, Harbor Freight deals, Substack, USPS Informed Delivery, Snapmaker, and repair request emails
- Task ID: cron:4146a8cc1cca:854f4ef05464483fb010f34cb3e1a13a; tool_call_id: call_313404fc97b25a7af0a0c7f2

## Concepts
- email envelope filtering
- JSON parsing
- cron monitoring
- syncoid alerts

## Files
- `/tmp/hm-default.json`
- `/tmp/hm-gmail.json`

_Importance: 4 · Confidence: 1_
