---
type: CommandRun
title: Listed recent Gmail envelopes with Himalaya CLI
description: Terminal query for the gmail account returned 10 email metadata rows successfully
resource: agentmemory://observation/obs_mxzltx02_d225fbf7377f
tags: ["Himalaya CLI", "Gmail account", "email envelope listing", "terminal command", "mailbox metadata", "commandrun"]
timestamp: 2026-12-23T04:00:11.090431+00:00
source: agentmemory
session_id: local-1a38e45284301ddc75378db83a7a2700521da720293270e29aa10b8951658a8c
importance: 2
confidence: 1
---
# Summary

A terminal command successfully listed the first 10 Gmail envelopes through the Himalaya CLI. The output mixes security and service alerts with a thread of replies from davec@mac.com about Hermes Agent. This provides recent mailbox metadata for triage.

## Facts
- Command used /opt/homebrew/bin/himalaya envelope list with --account gmail and --page-size 10, then piped through head -40.
- Exit code was 0 with no error message; status was ok.
- Newest message ID 114935 is a starred TurnKey security alert about NGINX and Linux kernel updates from TurnKey GNU/Linux, dated 2026-12-23 03:45+00:00, size 6.24 KiB.
- ID 114934 is a Re: Hermes Agent message from davec@mac.com dated 2026-12-22 21:01-06:00, size 10.24 KiB.
- ID 114933 is a starred Ground News digest titled The Daily Ground Dec 22nd dated 2026-12-23 02:42+00:00, size 89.07 KiB.
- ID 114929 is a starred Quora Suggested Spaces message titled Which photograph makes you feel the most uneasy? dated 2026-12-23 00:13+00:00, size 45.40 KiB.
- ID 114926 is a starred Plex message titled New sign-in to your Plex account dated 2026-12-22 22:43+00:00, size 16.84 KiB.
- The remaining five Re: Hermes Agent replies from davec@mac.com are IDs 114932 (2026-12-22 20:01-06:00, 8.92 KiB), 114931 (19:01-06:00, 9.20 KiB), 114930 (18:32-06:00, 9.55 KiB), 114928 (17:31-06:00, 9.46 KiB), and 114927 (17:02-06:00, 11.05 KiB).

## Concepts
- Himalaya CLI
- Gmail account
- email envelope listing
- terminal command
- mailbox metadata

_Importance: 2 · Confidence: 1_
