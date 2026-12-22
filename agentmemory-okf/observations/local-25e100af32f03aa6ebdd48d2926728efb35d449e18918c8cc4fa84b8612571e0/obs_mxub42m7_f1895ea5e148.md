---
type: CommandRun
title: Himalaya Gmail INBOX envelope list query
description: Listed 30 Gmail inbox envelopes via himalaya CLI
resource: agentmemory://observation/obs_mxub42m7_f1895ea5e148
tags: ["himalaya CLI", "Gmail IMAP", "email envelope listing", "commandrun"]
timestamp: 2026-12-19T11:01:18.271412+00:00
source: agentmemory
session_id: local-25e100af32f03aa6ebdd48d2926728efb35d449e18918c8cc4fa84b8612571e0
importance: 5
confidence: 1
---
# Summary

A terminal command executed himalaya to list 30 Gmail INBOX envelope headers successfully. The output includes multiple "Re: Hermes Agent" threads from davec@mac.com, Shopify billing notices, and other newsletters, providing email context for the Hermes Agent project.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail -m INBOX -s 30
- Status: ok, duration 1179 ms, no error
- Output table shows emails from davec@mac.com (Re: Hermes Agent), Quora Digest, Shopify Billing, TypeSafe AI, Ground News
- Date range spans 2026-12-18 to 2026-12-19 with mixed timezones (-06:00, +00:00)
- task_id: cron:4146a8cc1cca:33050fc5da09473fac2e564b8ba27333

## Concepts
- himalaya CLI
- Gmail IMAP
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
