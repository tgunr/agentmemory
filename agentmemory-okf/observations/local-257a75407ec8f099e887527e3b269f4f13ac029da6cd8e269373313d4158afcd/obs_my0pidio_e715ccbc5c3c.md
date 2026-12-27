---
type: CommandRun
title: List recent Gmail envelopes via himalaya
description: Cron task fetches latest 70 emails from gmail account
resource: agentmemory://observation/obs_my0pidio_e715ccbc5c3c
tags: ["email triage", "himalaya CLI", "cron task", "commandrun"]
timestamp: 2026-12-23T22:30:57.264187+00:00
source: agentmemory
session_id: local-257a75407ec8f099e887527e3b269f4f13ac029da6cd8e269373313d4158afcd
importance: 3
confidence: 1
---
# Summary

A scheduled cron task invoked himalaya to list the 70 most recent Gmail envelopes, parsing out ID, subject, sender, and date. The inbox contains several "Re: Hermes Agent" thread replies from davec@mac.com alongside promotional messages from Kilo, Quora Digest, MyMiniFactory, Atomm, VoIP.ms, and Makera.

## Facts
- Tool: himalaya envelope list --account gmail -s 70
- Output parsed with awk extracting ID, subject, sender, date fields separated by ┆
- Notable senders: davec@mac.com (multiple "Re: Hermes Agent" replies), Kilo, Quora Digest, MyMiniFactory, Atomm, VoIP.ms, Makera
- Emails dated around 2026-12-23 across various time zones
- Command completed successfully in 821ms with no errors

## Concepts
- email triage
- himalaya CLI
- cron task

_Importance: 3 · Confidence: 1_
