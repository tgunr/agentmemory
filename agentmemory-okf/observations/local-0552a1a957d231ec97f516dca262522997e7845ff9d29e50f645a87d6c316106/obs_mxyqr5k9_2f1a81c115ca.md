---
type: CommandRun
title: Listed Gmail envelopes using himalaya CLI
description: Ran himalaya envelope list for gmail account with page size 25
resource: agentmemory://observation/obs_mxyqr5k9_2f1a81c115ca
tags: ["himalaya", "email CLI", "envelope list", "Gmail", "commandrun"]
timestamp: 2026-12-22T13:30:14.121889+00:00
source: agentmemory
session_id: local-0552a1a957d231ec97f516dca262522997e7845ff9d29e50f645a87d6c316106
importance: 4
confidence: 1
---
# Summary

A terminal command listed the first 25 Gmail email envelopes using the himalaya CLI client. The command completed successfully in 1438 ms and returned a formatted table of recent emails, including threads about Hermes Agent, Terms updates from Shapr3D, and various newsletters. No files were modified; this was a read-only email listing operation.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25 2&>1 | head -50
- Tool: terminal; duration: 1438 ms; status: ok; no error
- Output is a table with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Sample senders include Shapr3D, davec@mac.com, Quora Digest, Ground News, WebCatalog, MyMiniFactory, Starlink, Google AI Studio, Nextdoor, Link
- Some rows have FLAGS set to asterisk (*), indicating flagged messages
- Dates range from 2026-12-21 to 2026-12-22 across multiple timezones (+00:00, -06:00, -08:00)

## Concepts
- himalaya
- email CLI
- envelope list
- Gmail

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
