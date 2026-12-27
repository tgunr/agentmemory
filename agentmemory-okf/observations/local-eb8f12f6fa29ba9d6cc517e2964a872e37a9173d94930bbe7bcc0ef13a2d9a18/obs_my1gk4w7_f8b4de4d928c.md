---
type: CommandRun
title: Query Amazon cookies from macOS Chrome profiles
description: Python sqlite3 script scanned Chrome Cookies DBs for host_key LIKE '%amazon%'
resource: agentmemory://observation/obs_my1gk4w7_f8b4de4d928c
tags: ["Chrome cookies SQLite database", "macOS application support paths", "browser session cookies", "Python sqlite3 query", "commandrun"]
timestamp: 2026-12-24T11:08:09.031348+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 5
confidence: 1
---
# Summary

An agent ran a local script to inspect Amazon login cookies stored in macOS Chrome profiles. It confirmed only the Default profile holds 14 Amazon-related cookies with session and tracking identifiers expiring between late December 2026 and January 2028. This is relevant for any browser-based automation or session handling work involving Amazon.

## Facts
- Command ran via python3 heredoc on macOS, copied each profile's Cookies file to a temp SQLite DB and queried host_key LIKE '%amazon%'
- Profiles checked: Default, Profile 1, Profile 2; only Default contained matches (14 rows); Profile 1 and Profile 2 had no Amazon cookies
- Cookie names found: at-main, i18n-prefs, lc-main, rx, sess-at-main, session-id, session-id-time, sso-state-main, sst-main, ubid-main, session-token, __Secure-id_dbp (host .amazon.com), csm-hit (www.amazon.com), x-main (.amazon.com)
- Expiry dates ranged from 2026-12-24 10:55:00 (__Secure-id_dbp) to 2028-01-25 16:13:40 (session-id, session-id-time, sso-state-main); several expire 2027-12-21 16:13:33-38
- Command was flagged for heredoc script execution and auto-approved by a previously saved 'always' approval; exit code 0, no errors

## Concepts
- Chrome cookies SQLite database
- macOS application support paths
- browser session cookies
- Python sqlite3 query

## Files
- `~/Library/Application Support/Google/Chrome/Default/Cookies`

_Importance: 5 · Confidence: 1_
