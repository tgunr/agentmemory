---
type: CommandRun
title: Himalaya Gmail envelope search executed via terminal
description: Searched Gmail account for emails after 2026-12-20 using himalaya CLI
resource: agentmemory://observation/obs_mxy8jp5u_7ff3362908b3
tags: ["himalaya CLI", "email search", "Gmail", "terminal command", "commandrun"]
timestamp: 2026-12-22T05:00:33.186552+00:00
source: agentmemory
session_id: local-6d44a6633e0b527624034a814d8a8f413851938d8fdf15ce57525f16dc321f00
importance: 4
confidence: 1
---
# Summary

A terminal command ran the himalaya CLI to enumerate Gmail envelope headers for messages after 2026-12-20. The query completed successfully in about 1.1 seconds, returning a paginated table of email metadata including subjects, senders, dates, and sizes, useful for inbox triage or automated email processing.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --page-size 60 --account gmail after 2026-12-20 2>& | head -70
- Duration: 1117 ms; status: ok; no error
- Results table included columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Notable subjects: multiple "Re: Hermes Agent" emails from davec@mac.com, "The Daily Ground Dec 21st" from Ground News, WebCatalog sign-in code email, MyMiniFactory promotional email
- Some emails flagged with * (likely seen flag); dates ranged from 2026-12-21 to 2026-12-22

## Concepts
- himalaya CLI
- email search
- Gmail
- terminal command

_Importance: 4 · Confidence: 1_
