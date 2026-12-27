---
type: CommandRun
title: SSH smbstatus sparsebundle lock check failed (quote error)
description: Remote command to inspect Samba locks on 10.1.2.1
resource: agentmemory://observation/obs_mxg60h95_2a67a2339aee
tags: ["Samba smbstatus locks", "sparsebundle", "shell quoting", "commandrun"]
timestamp: 2026-12-09T13:29:46.073185+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 3
confidence: 1
---
# Summary

An SSH command to inspect Samba locks for sparsebundle files on 10.1.2.1 failed locally due to shell quoting issues in the nested awk/sed pipeline. No remote data was retrieved; the quoting needs fixing before retrying.

## Facts
- Command: ssh -o BatchMode=yes root@10.1.2.1 'smbstatus --locks ... sparsebundle ...'
- Exit code 2 with error: unexpected EOF while looking for matching backtick-quote in bash eval
- Failure occurred in local /opt/homebrew/bin/bash eval, not on remote host
- Intended to list unique lock-holding PIDs/paths for sparsebundle files via smbstatus

## Concepts
- Samba smbstatus locks
- sparsebundle
- shell quoting

_Importance: 3 · Confidence: 1_
