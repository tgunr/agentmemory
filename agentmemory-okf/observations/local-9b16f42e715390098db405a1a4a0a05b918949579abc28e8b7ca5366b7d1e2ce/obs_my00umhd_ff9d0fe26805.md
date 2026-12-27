---
type: CommandRun
title: Unread Gmail envelopes listed via Himalaya
description: Command succeeded and returned visible unread messages; output was truncated.
resource: agentmemory://observation/obs_my00umhd_ff9d0fe26805
tags: ["email triage", "unread messages", "Himalaya CLI", "Gmail envelope search", "commandrun"]
timestamp: 2026-12-23T11:00:38.353230+00:00
source: agentmemory
session_id: local-9b16f42e715390098db405a1a4a0a05b918949579abc28e8b7ca5366b7d1e2ce
importance: 3
confidence: 1
---
# Summary

The Himalaya command successfully queried the Gmail account for messages not flagged as seen. It returned at least 13 visible unread envelopes spanning newsletters, alerts, forum summaries, and one security-related message, but the displayed output was truncated before completion.

## Facts
- Command: /opt/homebrew/bin/himalaya --account gmail envelope search 'not flag seen'
- Status: ok, no error, duration 840 ms.
- Visible unread message 114942: "A Heartfelt Holiday Thank You from Harvey — Merry Christmas & Happy New Year!" from Harvey Tools, 2026-12-23 09:01 UTC, 16.05 KiB.
- Visible unread message 114941: "Is Sydney Sweeney overrated?" from Quora Digest, 2026-12-23 08:11 UTC, 99.64 KiB.
- Visible unread message 114935: "TurnKey security alert - check NGINX and Linux kernel updates" from TurnKey GNU/Linux, 2026-12-23 03:45 UTC, 6.24 KiB.
- Visible unread message 114933: "The Daily Ground Dec 22nd" from Ground News, 2026-12-23 02:42 UTC, 89.07 KiB.
- Visible unread message 114929: "Which photograph makes you feel the most uneasy?" from Quora Suggested Spaces, 2026-12-23 00:13 UTC, 45.40 KiB.
- Visible unread message 114926: "New sign-in to your Plex account" from Plex, 2026-12-22 22:43 UTC, 16.84 KiB.
- Visible unread message 114924: "[Maker Forums] Summary" from Maker Forums, 2026-12-22 22:10 UTC, 66.71 KiB.
- Visible unread message 114923: "Carney scraps oil emissions cap and electric car mandate + US health spending jumps to $5.7 trillion in 2025" from Ground News, 2026-12-22 21:56 UTC, 87.33 KiB.
- Visible unread message 114922: "MY HUSBAND IS IN HOSPICE, I CAN’T..." from Trending on Nextdoor, 2026-12-22 21:52 UTC, 99.27 KiB.
- Visible unread message 114920: "What is the biggest no-no when being arrested?" from Quora Digest, 2026-12-22 21:07 UTC, 99.31 KiB.
- Visible unread message 114918: "Weather Alert: Weather Alert issued for Montgomery County." from Alerts in Northridge, 2026-12-22 20:41 UTC, 40.06 KiB.
- Visible unread message 114917: "Don't sleep on these deals! - Up to 50% off PDFs…" from MyMiniFactory, 2026-12-22 20:09 UTC, 78.84 KiB.
- Visible unread message 114913: subject beginning "3 new US state privacy laws start in 2027" from an unidentified sender; output was truncated before full row details.
- The result list was truncated, so the total number of unread messages is not shown.

## Concepts
- email triage
- unread messages
- Himalaya CLI
- Gmail envelope search

_Importance: 3 · Confidence: 1_
