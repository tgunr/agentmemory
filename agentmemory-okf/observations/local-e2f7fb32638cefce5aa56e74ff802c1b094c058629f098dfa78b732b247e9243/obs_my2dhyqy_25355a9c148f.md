---
type: CommandRun
title: himalaya envelope list for Gmail account
description: Listed 30 email envelopes from Gmail via himalaya CLI
resource: agentmemory://observation/obs_my2dhyqy_25355a9c148f
tags: ["himalaya CLI", "email envelope listing", "Gmail IMAP", "commandrun"]
timestamp: 2026-12-25T02:30:15.082949+00:00
source: agentmemory
session_id: local-e2f7fb32638cefce5aa56e74ff802c1b094c058629f098dfa78b732b247e9243
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya to list Gmail email envelopes in JSON format. The command completed successfully in 871ms, returning message metadata including IDs, subjects, senders, recipients, dates, sizes, and flags. The inbox contains mostly Hermes Agent thread emails plus a Plex security notification and a Termly marketing email.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 30 --json
- Tool: terminal, duration 871ms, status ok, no error
- Output: JSON array of email envelopes, truncated at 6000 characters
- Most emails dated 2026-12-24, between davec@mac.com and davec@polymicro.net
- Multiple "Re: Hermes Agent" thread messages with \Seen flag
- Plex sign-in notification from noreply@plex.tv (2026-12-24T18:12:13Z)
- Termly Partner Summit invitation from termlyservices@email.termly.io (2026-12-24T18:04:37Z)

## Concepts
- himalaya CLI
- email envelope listing
- Gmail IMAP

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
