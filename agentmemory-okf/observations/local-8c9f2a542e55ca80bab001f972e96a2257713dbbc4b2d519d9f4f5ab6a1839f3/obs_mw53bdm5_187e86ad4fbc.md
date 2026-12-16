---
type: CommandRun
title: Query Pi-hole database for Backblaze traffic
description: Executing remote SQLite queries via SSH on Pi-hole instance
resource: agentmemory://observation/obs_mw53bdm5_187e86ad4fbc
tags: ["SQLite", "Pi-hole", "DNS analytics", "remote database query", "commandrun"]
timestamp: 2026-11-06T14:49:05.451217+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 4
confidence: 1
---
# Summary

The command performed a remote analysis of the Pi-hole FTL database to identify queries containing the domain 'backblaze'. While the first part of the command (top 25 domains) returned no visible output in the provided snippet, the second part confirmed the total volume of queries in the database.

## Facts
- Target host: 10.1.2.1
- Database: /etc/pihole/pihole-FTL.db
- Total query count in database: 12,963,223
- Query date range: 2025-10-12 to 2026-01-11

## Concepts
- SQLite
- Pi-hole
- DNS analytics
- remote database query

## Files
- `/etc/pihole/pihole-FTL.db`

_Importance: 4 · Confidence: 1_
