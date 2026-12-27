---
type: CommandRun
title: List and count email envelope dates via himalaya
description: Routine inbox date-frequency check, exit 0
resource: agentmemory://observation/obs_my107jdb_125c4ee44aac
tags: ["email envelope listing", "himalaya CLI", "inbox date distribution", "commandrun"]
timestamp: 2026-12-24T03:30:27.407738+00:00
source: agentmemory
session_id: local-cd7219e5aa0adf334ea9eca0dc5f5c401b9f3e405482ab822103f6c2cbc90be9
importance: 2
confidence: 1
---
# Summary

A himalaya CLI query listed up to 80 inbox envelopes and tallied their date field. The inbox contains roughly 40+ emails concentrated on 2026-12-23, with a small peak of 4 at 17:03 UTC and otherwise mostly one per distinct timestamp. No errors occurred.

## Facts
- Command: himalaya envelope list --account default --page-size 80, extracting the 5th column (date) and tallying unique values
- Most frequent date: 4 emails at 2026-12-23 17:03+00:00
- Several dates had 2 emails each (20:00-06:00, 17:00-06:00, 15:00-06:00, 08:00-06:00)
- Remaining ~30+ dates each had a single email, spanning 2026-12-23 to 2026-12-24
- Exit code 0, no error

## Concepts
- email envelope listing
- himalaya CLI
- inbox date distribution

_Importance: 2 · Confidence: 1_
