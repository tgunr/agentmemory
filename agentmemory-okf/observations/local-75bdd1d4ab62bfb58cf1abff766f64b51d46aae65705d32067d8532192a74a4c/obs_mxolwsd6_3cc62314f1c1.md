---
type: CommandRun
title: Process and Symbol Inspection
description: Analyzing PIDs 41612 and 6668 and inspecting git binary symbols
resource: agentmemory://observation/obs_mxolwsd6_3cc62314f1c1
tags: ["process monitoring", "symbol table", "lsof", "nm", "atos", "undetermined symbols", "commandrun"]
timestamp: 2026-12-15T11:16:57.114397+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 4
confidence: 1
---
# Summary

The user executed a diagnostic command to monitor process elapsed time and file descriptors for two specific PIDs. The command also verified the availability of symbol interrogation tools and inspected the symbol table of the Git binary bundled with GitKraken.

## Facts
- PID 41612 (git) is running from /Applications/GitKraken.app/Contents/Resources/app.asar.unpacked/git/bin/git
- PID 41612 is accessing multiple .git/objects/pack files in /Users/davec/Desktop/OpenWarp
- The git binary has undefined symbols: _CFArrayCreate, _CFStringCreateWithCString, _FSEventStreamCreate, _FSEventStreamInvalidate, _FSEventStreamRelease
- Available debugging tools: /usr/bin/atos, /usr/bin/nm

## Concepts
- process monitoring
- symbol table
- lsof
- nm
- atos
- undetermined symbols

## Files
- `/Applications/GitKraken.app/Contents/Resources/app.asar.unpacked/git/bin/git`
- `/Users/davec/Desktop/OpenWarp/.git/objects/pack/pack-ffd401562b61dc5a5f5f3091ba78490c1500a3f0.idx`

_Importance: 4 · Confidence: 1_
