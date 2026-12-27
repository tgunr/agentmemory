---
type: CommandRun
title: Checked Python listening TCP ports via lsof
description: execute_code inspected listening sockets for Python processes
resource: agentmemory://observation/obs_muol1xev_11a82693ed43
tags: ["lsof", "TCP listening ports", "Python process inspection", "commandrun"]
timestamp: 2026-09-30T20:53:50.308861+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Ran lsof via execute_code to identify listening TCP sockets owned by Python processes. The check targeted specific PIDs (75669, 75660) with no results, then listed all Python listeners, revealing four active ports: 5001, 8787, 62558, and 59392. This port discovery is useful for debugging service availability or locating running debug/relay servers.

## Facts
- Python PID 6709 listens on TCP 127.0.0.1:5001
- Python PID 6719 listens on TCP *:8787
- Python PID 21113 listens on TCP 127.0.0.1:62558
- Python PID 21950 listens on TCP 127.0.0.1:59392
- PIDs 75669 and 75660 produced no LISTEN output
- Commands used: lsof -nP -p <pid> | grep LISTEN and lsof -nP -iTCP -sTCP:LISTEN | grep python

## Concepts
- lsof
- TCP listening ports
- Python process inspection

_Importance: 4 · Confidence: 1_
