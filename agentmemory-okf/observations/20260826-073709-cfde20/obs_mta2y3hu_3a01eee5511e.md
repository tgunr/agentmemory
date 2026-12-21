---
type: CommandRun
title: Top process memory usage on macOS
description: Terminal command inspected process RSS and returned five rows
resource: agentmemory://observation/obs_mta2y3hu_3a01eee5511e
tags: ["process memory usage", "RSS", "macOS", "ps command", "terminal diagnostics", "commandrun"]
timestamp: 2026-08-26T12:38:29.679109+00:00
source: agentmemory
session_id: 20260826_073709_cfde20
importance: 2
confidence: 1
---
# Summary

A terminal command captured process memory usage by listing process IDs, RSS values in MB, and command names. The highest reported RSS was WebKit's WebContent XPC service at 202.1 MB, followed by WindowServer and fileproviderd, providing a snapshot for local memory diagnostics.

## Facts
- Command ran ps with all processes, PID/RSS/command columns, and an awk formatter to display RSS in MB.
- Command exited with code 0 and printed header: PID, RSS(MB), COMMAND.
- PID 84517 used 202.1 MB: /System/Library/Frameworks/WebKit.framework/Versions/A/XPCServices/com.apple.WebKit.WebContent.xpc/Contents/MacOS/com.apple.WebKit.WebContent
- PID 178 used 63.4 MB: /System/Library/PrivateFrameworks/SkyLight.framework/Resources/WindowServer
- PID 81354 used 53.6 MB: /System/Library/PrivateFrameworks/FileProvider.framework/Support/fileproviderd
- PID 153 used 9.9 MB: /usr/sbin/securityd
- PID 62335 used 2.0 MB: rg

## Concepts
- process memory usage
- RSS
- macOS
- ps command
- terminal diagnostics

_Importance: 2 · Confidence: 1_
