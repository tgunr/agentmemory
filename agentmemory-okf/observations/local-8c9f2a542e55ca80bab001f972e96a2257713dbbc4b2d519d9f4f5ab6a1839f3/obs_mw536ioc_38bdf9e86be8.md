---
type: CommandRun
title: Failed Pi-hole SQLite query via SSH for Backblaze domains
description: SSH to root@10.1.2.1 to inspect /etc/pihole/pihole-FTL.db
resource: agentmemory://observation/obs_mw536ioc_38bdf9e86be8
tags: ["Pi-hole FTL database", "SQLite", "SSH remote command execution", "shell quoting and escaping", "pihole-FTL.db", "commandrun"]
timestamp: 2026-11-06T14:45:18.728009+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 5
confidence: 1
---
# Summary

An SSH command was run to query the Pi-hole FTL SQLite database for DNS queries involving Backblaze domains. The table listing succeeded, confirming database access, but the query portion failed because zsh could not interpret the === separator due to quoting issues in the nested command string. The result is an incomplete investigation with no query data returned.

## Facts
- SSH target: root@10.1.2.1 using BatchMode=yes
- Database path: /etc/pihole/pihole-FTL.db
- Tables listed successfully: addinfo_by_id, domain_by_id, network, session, aliasclient, forward_by_id, network_addresses, client_by_id, ftl, queries, counters, message, query_storage
- Intended query: join queries and network_addresses where domain like %backblaze%, group by IP and domain, order by count desc limit 20
- Command failed with exit_code 1; zsh error: zsh:1: == not found
- Failure caused by shell quoting/escaping breaking the echo === separator within the remote command string

## Concepts
- Pi-hole FTL database
- SQLite
- SSH remote command execution
- shell quoting and escaping
- pihole-FTL.db

## Files
- `/etc/pihole/pihole-FTL.db`

_Importance: 5 · Confidence: 1_
