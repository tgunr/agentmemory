---
type: CommandRun
title: SSH inspection of Hermes app and LevelDB storage on remote Mac
description: Connected to davec@192.168.88.128 to check Hermes state
resource: agentmemory://observation/obs_mv2q8snh_bd6b86998f6c
tags: ["SSH remote inspection", "LevelDB storage", "macOS application bundle", "Hermes app", "commandrun"]
timestamp: 2026-10-10T18:27:55.274081+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 5
confidence: 1
---
# Summary

An SSH command was run against a remote Mac to inspect the Hermes application. The command confirmed LevelDB storage files are present, the Hermes app bundle exists at /Applications/Hermes.app, but the application is not currently running.

## Facts
- SSH to 192.168.88.128 as davec succeeded with ED25519 host key added
- LevelDB storage exists at ~/Library/Application Support/Hermes/Local Storage/leveldb/ with .ldb files (000005.ldb, 012155.ldb)
- Hermes.app is not currently running (ps aux returned no matching process)
- Hermes.app bundle exists at /Applications/Hermes.app with a Contents directory

## Concepts
- SSH remote inspection
- LevelDB storage
- macOS application bundle
- Hermes app

## Files
- `~/Library/Application Support/Hermes/Local Storage/leveldb/`
- `/Applications/Hermes.app`

_Importance: 5 · Confidence: 1_
