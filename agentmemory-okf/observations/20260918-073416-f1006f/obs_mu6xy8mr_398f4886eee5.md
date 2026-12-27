---
type: CommandRun
title: Inspected SMB mounts and python process state
description: Ran mount/df/lsof to check volumes and PID 25894
resource: agentmemory://observation/obs_mu6xy8mr_398f4886eee5
tags: ["SMB mount", "macOS volume inspection", "process inspection with lsof", "df disk usage", "commandrun"]
timestamp: 2026-09-18T12:35:02.064460+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 3
confidence: 1
---
# Summary

Ran a diagnostic command listing SMB mounts matching ai/work/davec, disk usage for /Volumes/AI and /Volumes/work, and open files for PID 25894. Found the ai SMB share mounted and healthy, while the work volume is absent. The target process is a miniconda python3.13 instance running in a terminal session under user davec.

## Facts
- Multiple SMB shares mounted from //davec@SAMBA including ai, davet, alpha, beta, 3cl, www, mcp, zips, design, projects
- /Volumes/work does not exist; df reported "No such file or directory"
- /Volumes/ai is 1.2Ti total, 579Gi used, 622Gi available, 49% capacity, mounted via smbfs
- PID 25894 is python3.1 (miniconda python3.13) running as user davec with cwd /Users/davec
- Process stdio (fd 0,1,2) attached to /dev/ttys011

## Concepts
- SMB mount
- macOS volume inspection
- process inspection with lsof
- df disk usage

## Files
- `/Volumes/ai`
- `/Users/davec`
- `/dev/ttys011`

_Importance: 3 · Confidence: 1_
