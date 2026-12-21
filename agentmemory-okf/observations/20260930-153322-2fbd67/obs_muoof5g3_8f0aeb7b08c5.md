---
type: FileRead
title: Read imgtagplus CLI server and sandbox options
description: Reading /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py lines 313-332
resource: agentmemory://observation/obs_muoof5g3_8f0aeb7b08c5
tags: ["CLI argument parsing", "Web UI server management", "sandbox mode", "file system access control", "fileread"]
timestamp: 2026-09-30T22:28:06.095402+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 2
confidence: 1
---
# Summary

A slice of the imgtagplus CLI parser was read, covering server lifecycle and filesystem-access controls. The flags show how to start, stop, or restart the Web UI and how sandbox mode and the full-filesystem-access override affect file picker permissions.

## Facts
- Read a 20-line slice of /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py from line 313 with limit 20; the file has 477 total lines and is 17,216 bytes, so output was truncated.
- The CLI argument parser defines --start-server, --stop-server, and --restart-server for managing the Web UI server, including background start and restart behavior.
- --full-file-system-access, with alias --ffsa, allows the Web UI file picker to access the entire file system.
- --sandbox defaults to True and its help text says Web UI runs in sandbox mode by default, restricting the file picker to the sandbox directory.
- --sandbox-dir is a Path argument with default None, while its help text states the default is ./sandbox.

## Concepts
- CLI argument parsing
- Web UI server management
- sandbox mode
- file system access control

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py`

_Importance: 2 · Confidence: 1_
