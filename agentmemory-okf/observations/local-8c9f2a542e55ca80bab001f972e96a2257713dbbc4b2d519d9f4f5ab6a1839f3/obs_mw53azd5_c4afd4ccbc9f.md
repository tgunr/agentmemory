---
type: CommandRun
title: Query Pi-hole SQLite database via SSH
description: Searching for Backblaze related domains in pihole-FTL.db
resource: agentmemory://observation/obs_mw53azd5_c4afd4ccbc9f
tags: ["sqlite3", "Pi-hole", "domain filtering", "SSH remote command", "commandrun"]
timestamp: 2026-11-06T14:48:46.979676+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 3
confidence: 1
---
# Summary

The command queried the Pi-hole FTL database to identify domain IDs and names associated with Backblaze. This was done to analyze or potentially manage domain filtering for Backblaze services.

## Facts
- Executed remote sqlite3 command on 10.1.2.1
- Found 7 domains matching patterns: %backblaze%, %b2-, or %b2api%
- Domains include hub.backblaze.com, www.backblaze.com, f001.backblazeb2.com, and others

## Concepts
- sqlite3
- Pi-hole
- domain filtering
- SSH remote command

## Files
- `/etc/pihole/pihole-FTL.db`

_Importance: 3 · Confidence: 1_
