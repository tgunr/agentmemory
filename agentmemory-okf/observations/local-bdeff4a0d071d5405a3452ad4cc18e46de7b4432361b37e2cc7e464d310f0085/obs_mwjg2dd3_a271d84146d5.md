---
type: CommandRun
title: CuaDriver running as macOS launchd service
description: Terminal inspection of launch agents and process tree
resource: agentmemory://observation/obs_mwjg2dd3_a271d84146d5
tags: ["macOS launchd", "launchctl", "background service", "CuaDriver", "プロセス管理", "commandrun"]
timestamp: 2026-11-16T15:54:46.233768+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 5
confidence: 1
---
# Summary

Ran launchctl, sfltool, and ps commands to locate the CuaDriver service on macOS. Found PID 24695 running cua-driver serve as a child of launchd (PID 1), confirming CuaDriver operates as a persistent background service registered with launchctl rather than a user-login item.

## Facts
- PID 24695 is running /Applications/CuaDriver.app/Contents/MacOS/cua-driver serve
- Process launched at Mon Nov 16 09:54:17 2026 with parent PID 1 (/sbin/launchd)
- launchctl lists it as application.com.trycua.driver.835058126.835058132.F58F07B7-40B9-4AFF-888F-654B977AE23A
- sfltool dumpbtm returned no background items matching cua

## Concepts
- macOS launchd
- launchctl
- background service
- CuaDriver
- プロセス管理

## Files
- `/Applications/CuaDriver.app/Contents/MacOS/cua-driver`

_Importance: 5 · Confidence: 1_
