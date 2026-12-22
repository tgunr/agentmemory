---
type: CommandRun
title: SSH query Pi-hole DNS logs for Backblaze B2 API domains
description: Ran sqlite3 on remote 10.1.2.1 to analyze pihole-FTL.db query history
resource: agentmemory://observation/obs_mw537rjd_caaf483a1e7c
tags: ["Pi-hole DNS logging", "sqlite3 query", "Backblaze B2 API", "network monitoring", "commandrun"]
timestamp: 2026-11-06T14:46:16.869515+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 5
confidence: 1
---
# Summary

An SSH command was run against a remote Pi-hole server to inspect DNS query logs for Backblaze B2 API-related domains. The sqlite3 query aggregates query counts per client IP and domain, sorted by frequency. The command completed successfully but returned no visible output, indicating either no matching records exist or output capture was empty.

## Facts
- Executed SSH as root to 10.1.2.1 using BatchMode=yes
- Queried /etc/pihole/pihole-FTL.db for DNS queries matching %backblaze% or %b2api%
- Query joins queries table with network_addresses on network_id=client
- Results grouped by na.ip and q.domain, ordered by count descending, limited to 20 rows
- Selected columns: client IP, client name, domain, count, and latest query timestamp in local time
- Command exited with code 0, produced empty stdout output, no errors

## Concepts
- Pi-hole DNS logging
- sqlite3 query
- Backblaze B2 API
- network monitoring

## Files
- `/etc/pihole/pihole-FTL.db`

_Importance: 5 · Confidence: 1_
