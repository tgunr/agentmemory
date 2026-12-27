---
type: CommandRun
title: Inspected uvicorn config.py bind_socket method
description: Read lines 568-625 of uvicorn/config.py from project venv
resource: agentmemory://observation/obs_mwzad2um_f7df56aae060
tags: ["uvicorn config.py socket binding", "Python sysconfig site-packages introspection", "ASGI server startup", "commandrun"]
timestamp: 2026-11-27T17:59:27.406411+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 3
confidence: 1
---
# Summary

The agent inspected uvicorn's socket binding implementation to understand how the server binds to Unix sockets, file descriptors, and network addresses. This reveals the startup failure handling, logging format, and reload condition logic used by the ASGI server in the imgtagplus project.

## Facts
- Command used sysconfig to locate site-packages: /Users/davec/Desktop/DXF/imgtagplus/.venv/lib/python3.14/site-packages
- Read lines 568-625 of uvicorn/config.py, showing bind_socket() method and should_reload property
- bind_socket handles Unix domain sockets (uds), file descriptors (fd), and TCP/IP (IPv4/IPv6) with SO_REUSEADDR
- UDS binding sets permissions to 0o666 and logs "Uvicorn running on unix socket"
- should_reload returns True only when app is a string and reload is enabled
- Command exited 0 with no error; auto-approved via saved 'always' approval for -c script execution
- Python version is 3.14

## Concepts
- uvicorn config.py socket binding
- Python sysconfig site-packages introspection
- ASGI server startup

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/.venv/lib/python3.14/site-packages/uvicorn/config.py`

_Importance: 3 · Confidence: 1_
