---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Retrieved 60 most recent emails from Gmail account
resource: agentmemory://observation/obs_mxvso7vr_a54ec475e327
tags: ["himalaya CLI", "email envelope listing", "Gmail", "terminal command", "commandrun"]
timestamp: 2026-12-20T12:00:37.860916+00:00
source: agentmemory
session_id: local-ff6f5732b2087811565b6601539732c6265b75a2c9e1a3d2148a00c2344b57cc
importance: 3
confidence: 1
---
# Summary

The terminal command listed recent Gmail envelopes using the himalaya CLI tool, filtering out Hermes Agent replies and showing up to 60 messages. The output displays email metadata including subjects, senders, dates, and sizes, with most messages flagged and dates clustered around December 19-20, 2026. This provides visibility into recent inbox activity for the Gmail account.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 60
- Output filtered with grep -v "Re: Hermes Agent" and sed -n '1,60p'
- Displayed columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Sample senders include Harvey Tools, Quora Digest, Ollama, Apple, Ground News, Shop
- Message dates range from 2026-12-19 to 2026-12-20
- Email sizes range from approximately 15 KiB to 106 KiB
- Most messages carry the * flag; message 114754 has no flag

## Concepts
- himalaya CLI
- email envelope listing
- Gmail
- terminal command

_Importance: 3 · Confidence: 1_
