---
type: CommandRun
title: Himalaya envelope search on Junk folder
description: Searched Junk emails after 2026-12-23 via terminal
resource: agentmemory://observation/obs_my2l0jbl_c6a146b658e0
tags: ["himalaya", "email CLI", "envelope search", "Junk folder", "commandrun"]
timestamp: 2026-12-25T06:00:38.865741+00:00
source: agentmemory
session_id: local-23d62bf7fa372d39481ea186ff821bdd31102f66618e0d8fa75adcaca4eec9b6
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya to list email envelopes in the Junk folder for messages after 2026-12-23. The command succeeded in 1592 ms and returned a table of roughly 30 junk messages with subjects, senders, dates, and sizes, useful for auditing junk mail volume.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default -m Junk -s 30 "after 2026-12-23"
- Status: ok, duration 1592 ms, no error
- Returned envelope rows with ID, flags, subject, from, date, and size columns
- Sample emails include Oprah Favorites, LinkedIn notifications, and junk/scam subjects dated 2026-12-23 to 2026-12-24
- Observed email IDs range from 267776 to 267796+

## Concepts
- himalaya
- email CLI
- envelope search
- Junk folder

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
