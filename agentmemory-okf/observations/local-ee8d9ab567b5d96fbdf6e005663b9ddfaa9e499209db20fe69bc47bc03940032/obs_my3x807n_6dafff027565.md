---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Ran himalaya envelope list --account gmail --page-size 20
resource: agentmemory://observation/obs_my3x807n_6dafff027565
tags: ["himalaya CLI", "email envelope listing", "Gmail", "commandrun"]
timestamp: 2026-12-26T04:30:08.915136+00:00
source: agentmemory
session_id: local-ee8d9ab567b5d96fbdf6e005663b9ddfaa9e499209db20fe69bc47bc03940032
importance: 2
confidence: 1
---
# Summary

A terminal command listed the 20 most recent Gmail envelopes using the himalaya CLI. The output shows a mix of Apple account reset emails, ongoing Hermes Agent thread replies from davec@mac.com, a Ground News digest, and a Facebook security alert. This is a routine read operation with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 20 2&>1 | head -40
- Exit code: 0, status: ok, duration: 589ms
- 20 emails listed with IDs 115041-115079; subjects include Apple password resets, Re: Hermes Agent replies, The Daily Ground Dec 25th, and a Facebook login alert
- Senders include Apple, davec@mac.com, Ground News, and Facebook
- Dates range from 2026-12-25 to 2026-12-26

## Concepts
- himalaya CLI
- email envelope listing
- Gmail

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
