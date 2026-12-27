---
type: CommandRun
title: Listed Gmail envelopes with Himalaya CLI
description: Himalaya envelope list for gmail, page-size 25, truncated by head
resource: agentmemory://observation/obs_mxzwjs2d_f563be6e8c21
tags: ["Himalaya CLI", "email envelope listing", "Gmail account", "terminal pipe", "commandrun"]
timestamp: 2026-12-23T09:00:13.909758+00:00
source: agentmemory
session_id: local-0b2ffe407970f988a52e0cd253944826424c560bcec9a73649d1e4722c281845
importance: 2
confidence: 1
---
# Summary

A terminal call used the Himalaya command-line mail client to list recent Gmail message envelopes. The result showed a table of message metadata for the current Gmail account and was cut off by the head pipe. This gives a quick snapshot of recent inbox activity and flagged messages.

## Facts
- Terminal command completed successfully in 798 ms with no error.
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25 2>&1 | head -40
- Output is an email envelope table with columns for ID, FLAGS, SUBJECT, FROM, DATE, and SIZE.
- Most recent listed message is ID 114941, flagged with *, subject Is Sydney Sweeney overrated?, from Quora Digest, dated 2026-12-23 08:11+00:00, size 99.64 KiB.
- Several Re: Hermes Agent replies from davec@mac.com are listed between 2026-12-22 17:02-06:00 and 2026-12-23 02:01-06:00, with sizes around 8.86 to 11.05 KiB.
- Flagged items include a TurnKey GNU/Linux security alert about NGINX and Linux kernel updates (ID 114935), The Daily Ground Dec 22nd from Ground News (ID 114933), a Quora Suggested Spaces prompt (ID 114929), and a Plex sign-in notice beginning at ID 114926; the observed output is truncated after that row.

## Concepts
- Himalaya CLI
- email envelope listing
- Gmail account
- terminal pipe

_Importance: 2 · Confidence: 1_
