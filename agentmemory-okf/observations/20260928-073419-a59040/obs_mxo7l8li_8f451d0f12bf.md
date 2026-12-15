---
type: CommandRun
title: Network probe via /dev/tcp
description: Executing a raw HTTP GET request using bash TCP redirection
resource: agentmemory://observation/obs_mxo7l8li_8f451d0f12bf
tags: ["bash /dev/tcp", "raw HTTP request", "network probing", "commandrun"]
timestamp: 2026-12-15T04:36:03.654712+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

The agent executed a low-level bash command to perform a raw HTTP GET request to an internal IP address. This was used to probe connectivity or fetch initial data from cloud.polymicro.net without using curl or wget.

## Facts
- Command used bash /dev/tcp/10.1.2.1/80 to establish a connection
- Targeted Host header: cloud.polymicro.net
- Command was flagged as a potential reverse shell but auto-approved
- The command successfully returned exit code 0

## Concepts
- bash /dev/tcp
- raw HTTP request
- network probing

_Importance: 4 · Confidence: 1_
