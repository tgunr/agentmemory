---
type: CommandRun
title: Inspected Chrome cookie database for Amazon entries
description: macOS terminal check of Chrome, Chromium, and Safari cookie stores
resource: agentmemory://observation/obs_my1gqy7d_9ec85b26e229
tags: ["Chrome cookie SQLite database", "browser profile inspection", "macOS", "Amazon session cookies", "commandrun"]
timestamp: 2026-12-24T11:13:26.953568+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 4
confidence: 1
---
# Summary

The terminal command searched Chrome profiles for a Cookies database and counted Amazon-related cookies by copying the database to a temporary SQLite file. It found 14 matching cookies in the Default Chrome profile, while Chromium and Safari showed no comparable cookie database in the quick inspection. This suggests Chrome is the likely browser store for Amazon session data, but only cookie counts were checked, not values.

## Facts
- Chrome profile directory on macOS is /Users/davec/Library/Application Support/Google/Chrome/ and contains Default.
- A read-only copy of /Users/davec/Library/Application Support/Google/Chrome/Default/Cookies was queried with SQLite; it contains 14 cookies whose host_key matches '%amazon%'.
- Chromium support directory contains Crashpad and NativeMessagingHosts but no visible Cookies directory in the listing.
- Safari cookie directory check at ~/Library/Cookies/ returned no entries.
- Command exited 0; the heredoc Python script was auto-approved under a prior always approval.

## Concepts
- Chrome cookie SQLite database
- browser profile inspection
- macOS
- Amazon session cookies

## Files
- `/Users/davec/Library/Application Support/Google/Chrome/Default/Cookies`

_Importance: 4 · Confidence: 1_
