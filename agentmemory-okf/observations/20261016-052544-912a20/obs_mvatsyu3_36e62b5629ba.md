---
type: discovery
title: Located Kilo Desktop app support and log directories
description: macOS terminal exploration of ~/Library/Application Support/Kilo Desktop
resource: agentmemory://observation/obs_mvatsyu3_36e62b5629ba
tags: ["macOS Application Support directory", "Electron app data layout", "log file discovery", "Kilo Desktop", "~/Library/Logs", "discovery"]
timestamp: 2026-10-16T10:29:44.664481+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 4
confidence: 1
---
# Summary

A terminal command listed Kilo Desktop's Application Support directory and searched for log files. The directory contains typical Electron/Chromium artifacts (Cookies, Local Storage, Session Storage, GPU caches) plus Kilo-specific subdirs (launchdarkly, plugins, sentry). Log files were located both in Session Storage and in ~/Library/Logs/Kilo/main.log, which may be relevant for debugging or log shipping.

## Facts
- Application support dir: /Users/davec/Library/Application Support/Kilo Desktop/
- Directory contains Electron-style caches: Cache, Code Cache, Cookies, GPUCache, Local Storage, Session Storage, blob_storage
- Symlinks present: SingletonCookie, SingletonLock, SingletonSocket pointing into /var/folders/
- Notable subdirs: launchdarkly, plugins, sentry; files: preferences.json, DIPS
- Log files found in Session Storage: 000003.log, LOG, LOG.old
- Mac convention log dir: /Users/davec/Library/Logs/Kilo/main.log (223733 bytes)
- Hostname: Mini.local; user: davec

## Concepts
- macOS Application Support directory
- Electron app data layout
- log file discovery
- Kilo Desktop
- ~/Library/Logs

## Files
- `/Users/davec/Library/Application Support/Kilo Desktop/`
- `/Users/davec/Library/Application Support/Kilo Desktop/Session Storage/000003.log`
- `/Users/davec/Library/Application Support/Kilo Desktop/Session Storage/LOG`
- `/Users/davec/Library/Application Support/Kilo Desktop/Session Storage/LOG.old`
- `/Users/davec/Library/Logs/Kilo/main.log`

_Importance: 4 · Confidence: 1_
