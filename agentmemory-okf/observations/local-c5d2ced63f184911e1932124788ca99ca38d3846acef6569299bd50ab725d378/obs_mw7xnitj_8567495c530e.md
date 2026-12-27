---
type: CommandRun
title: Remote Samba process file-descriptor and log diagnostics
description: SSH diagnostic to 10.1.2.1 inspecting /proc/122909/fd and /var/log/samba/log.pro
resource: agentmemory://observation/obs_mw7xnitj_8567495c530e
tags: ["Samba logging", "NT_STATUS error codes", "process file descriptors", "remote SSH diagnostics", "commandrun"]
timestamp: 2026-11-08T14:33:52.899839+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 4
confidence: 1
---
# Summary

A remote diagnostic was run against 10.1.2.1 to inspect open file descriptors for process 122909 and summarize Samba log errors. The descriptor data shows heavy usage under several absolute path prefixes, while the log counts indicate mostly successful operations with some object/file-not-found and one connection-reset events. The exit code was 0, so the command completed successfully.

## Facts
- Command ran via SSH as root@10.1.2.1 with BatchMode=yes, ConnectTimeout=5, and a 30-second timeout.
- Top open-file prefixes from /proc/122909/fd were /beta/3cl (16245), /Contents/Resources (2112), /Versions/A (239), /Contents/Frameworks (221), /Versions/Current (176), /home/davec (128), /Page1 (63), /reflowsolderingtoasteroven_files/bootloader (44), /LUFA/Drivers (39), and /Page2 (32).
- Non-absolute fd basename counts included Jig (224), Vise (95), Holder (87), Table (62), and Tool (62).
- Samba log.pro errors showed NT_STATUS_OK 266 times, NT_STATUS_OBJECT_NAME_NOT_FOUND 60 times, NT_STATUS_NO_SUCH_FILE 2 times, and NT_STATUS_CONNECTION_RESET 1 time.
- The remote command exited with code 0.

## Concepts
- Samba logging
- NT_STATUS error codes
- process file descriptors
- remote SSH diagnostics

## Files
- `/var/log/samba/log.pro`
- `/proc/122909/fd`

_Importance: 4 · Confidence: 1_
