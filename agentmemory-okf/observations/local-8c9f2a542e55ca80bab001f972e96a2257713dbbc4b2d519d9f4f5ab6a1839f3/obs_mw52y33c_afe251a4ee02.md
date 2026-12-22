---
type: CommandRun
title: SSH reconnaissance of root@10.1.2.1 port 443
description: Remote inventory of /root and ss port-443 socket activity
resource: agentmemory://observation/obs_mw52y33c_afe251a4ee02
tags: ["SSH remote command execution", "port 443 / HTTPS monitoring", "apache2 web server", "ss socket statistics", "commandrun"]
timestamp: 2026-11-06T14:38:45.285357+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 5
confidence: 1
---
# Summary

An SSH command was run against root@10.1.2.1 to inventory /root and inspect port 443 network activity. Results show apache2 listening on HTTPS port 443 and multiple outbound HTTPS connections from netdata, Plex Media Server, and npm processes, giving a snapshot of the host's web service and external connectivity.

## Facts
- Executed: ssh -o BatchMode=yes -o ConnectTimeout=8 root@10.1.2.1 'ls /root; echo ---; ss -tunp 2>/dev/null | grep -E "443" | head -20'
- Listed /root directory contents on remote host 10.1.2.1
- apache2 (pid 183749) is listening on port 443 for both IPv4 and IPv6
- Outbound ESTABLISHED connections to port 443 from netdata (pid 7447), Plex Media Server (pid 7023), and npm exec processes (pid 232066, pid 232052)
- apcupsd (pid 6929) has localhost connections between ports 3551 and 44398

## Concepts
- SSH remote command execution
- port 443 / HTTPS monitoring
- apache2 web server
- ss socket statistics

_Importance: 5 · Confidence: 1_
