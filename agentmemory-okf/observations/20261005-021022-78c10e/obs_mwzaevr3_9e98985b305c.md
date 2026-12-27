---
type: CommandRun
title: Python asyncio IPv6-only socket rejects IPv4 connections
description: Terminal command via heredoc on macOS with Python 3.14.7
resource: agentmemory://observation/obs_mwzaevr3_9e98985b305c
tags: ["asyncio", "IPv6-only socket", "IPV6_V6ONLY socket option", "dual-stack networking", "Python 3.14 asyncio", "commandrun"]
timestamp: 2026-11-27T18:00:51.519061+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

A diagnostic Python script was run to test asyncio dual-stack socket behavior. The server bound to '::' (IPv6) with V6ONLY enabled, so it only listened on IPv6. An attempted IPv4 connection to 127.0.0.1:5097 was refused, confirming that an IPv6-only socket does not accept IPv4 clients on this macOS/Python 3.14 environment. This matters for understanding network connectivity constraints in the project.

## Facts
- Command used /Users/davec/Desktop/DXF/imgtagplus/.venv/bin/python with a heredoc script
- asyncio.start_server bound to host='::' port 5097 produced listener family 30 (AF_INET6) with IPV6_V6ONLY=1
- IPv4 connection to 127.0.0.1:5097 failed with ConnectionRefusedError [Errno 61]
- Script exited with code 1 (is_error: true) before reaching the IPv6 ::1 connection test
- Command was auto-approved by a saved 'always' approval for script execution via heredoc
- task_id: 20261005_021022_78c10e; tool_call_id: call_cb2e4c30f63c450fa2d22503

## Concepts
- asyncio
- IPv6-only socket
- IPV6_V6ONLY socket option
- dual-stack networking
- Python 3.14 asyncio

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/.venv/bin/python`

_Importance: 5 · Confidence: 1_
