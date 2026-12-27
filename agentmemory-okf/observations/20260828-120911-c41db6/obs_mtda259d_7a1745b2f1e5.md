---
type: FileRead
title: Read Hermes connections.json and userData directory
description: Inspected saved connection profiles and Hermes support files
resource: agentmemory://observation/obs_mtda259d_7a1745b2f1e5
tags: ["connection profiles", "SSH targets", "Electron userData", "fileread"]
timestamp: 2026-08-28T18:20:54.430389+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 2
confidence: 1
---
# Summary

The command displayed the saved Hermes connection profiles and listed the application support directory. It confirms local is the primary and last-used connection while pve and pro are configured SSH targets.

## Facts
- connections.json version 2 with primary and lastUsed set to "local"
- launchMode is "primary"
- Connections include local device, pve SSH at 10.1.2.1 as davec, and pro SSH at pro.local as davec
- Hermes support directory contains active-profile.json, backend-ownership.json, connection.json, Cache, Code Cache, and other Electron data

## Concepts
- connection profiles
- SSH targets
- Electron userData

## Files
- `/Users/davec/Library/Application Support/Hermes/connections.json`

_Importance: 2 · Confidence: 1_
