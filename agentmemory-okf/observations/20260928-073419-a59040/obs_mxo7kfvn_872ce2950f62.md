---
type: CommandRun
title: Network connectivity test for imap.gmail.com
description: Testing connectivity to Gmail IMAP via curl with custom resolve
resource: agentmemory://observation/obs_mxo7kfvn_872ce2950f62
tags: ["network connectivity", "imap", "curl timeout", "dns resolution", "commandrun"]
timestamp: 2026-12-15T04:35:26.435448+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

A curl command was executed to test connectivity to Gmail's IMAP service using a specific IP resolution. The command timed out (rc=124), suggesting the target host or port is unreachable from the current environment.

## Facts
- Command attempted to connect to imap.gmail.com:993 via 142.250.0.109
- Command returned exit code rc=124
- rc=124 indicates a timeout occurred during the command execution

## Concepts
- network connectivity
- imap
- curl timeout
- dns resolution

_Importance: 4 · Confidence: 1_
