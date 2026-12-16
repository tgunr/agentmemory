---
type: Search
title: Search for gateway.sock usage and creation
description: Investigating unix socket implementation in gateway and hermes_cli
resource: agentmemory://observation/obs_mta6rxgv_757149a7d658
tags: ["Unix domain socket", "asyncio.start_unix_server", "AF_UNIX", "IPC (Inter-process communication)", "search"]
timestamp: 2026-08-26T14:25:40.396190+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 6
confidence: 1
---
# Summary

The search identified the primary location for gateway.sock management within ./gateway/control_socket.py. It confirmed that the socket is created using asyncio and that a pointer file tracks its actual location.

## Facts
- gateway.sock is defined in ./gateway/control_socket.py as _SOCKET_FILENAME
- The socket path is stored in $HERMES_HOME/gateway.sock.path
- ./gateway/control_socket.py uses asyncio.start_unix_server to manage the socket
- ./gateway/control_socket.py implements _query_unix_socket using socket.AF_UNIX
- ./gateway/scale_to_zero.py uses unix sockets for Fly Machines API interaction via /.fly/api

## Concepts
- Unix domain socket
- asyncio.start_unix_server
- AF_UNIX
- IPC (Inter-process communication)

## Files
- `./gateway/control_socket.py`
- `./gateway/scale_to_zero.py`
- `./gateway/run.py`
- `./gateway/systemd_notify.py`
- `./hermes_cli/web_server.py`

_Importance: 6 · Confidence: 1_
