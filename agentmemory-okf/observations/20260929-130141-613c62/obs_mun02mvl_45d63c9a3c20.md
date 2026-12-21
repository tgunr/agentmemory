---
type: CommandRun
title: Renamed directory openwarp to OpenWarp preserving inode
description: case-only directory rename on /Users/davec/Desktop
resource: agentmemory://observation/obs_mun02mvl_45d63c9a3c20
tags: ["directory rename", "inode preservation", "filesystem case change", "commandrun"]
timestamp: 2026-09-29T18:18:45.198166+00:00
source: agentmemory
session_id: 20260929_130141_613c62
importance: 5
confidence: 1
---
# Summary

A case-only rename of the directory openwarp to OpenWarp was performed using an intermediate temporary name. The inode remained 634779576 before and after, confirming the directory identity and data were preserved on the filesystem.

## Facts
- Directory renamed from openwarp to OpenWarp via intermediate mv to .openwarp-casefix-tmp
- Inode before: 634779576; inode after: 634779576 — preserved
- Exit code 0; confirmed "same directory, data intact"
- Working directory: /Users/davec/Desktop

## Concepts
- directory rename
- inode preservation
- filesystem case change

## Files
- `/Users/davec/Desktop/openwarp`
- `/Users/davec/Desktop/OpenWarp`

_Importance: 5 · Confidence: 1_
