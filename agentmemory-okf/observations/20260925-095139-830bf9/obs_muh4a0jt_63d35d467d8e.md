---
type: CommandRun
title: Search for App Extensions
description: Locating appex and qlgenerator files in MakerLook.app
resource: agentmemory://observation/obs_muh4a0jt_63d35d467d8e
tags: ["macOS App Extensions", "appex", "Quick Look generator", "qlgenerator", "commandrun"]
timestamp: 2026-09-25T15:29:50.918502+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 2
confidence: 1
---
# Summary

The user attempted to locate app extensions and Quick Look generators within the MakerLook application bundle. The search returned no matching files, indicating these specific extension types are not present within the first four levels of the application directory.

## Facts
- Command executed: find /Applications/MakerLook.app -maxdepth 4 -type f \( -name '*.appex' -o -name '*.qlgenerator' \) 2>/dev/null | sort
- Search target: /Applications/MakerLook.app
- Search extensions: .appex (App Extensions) and .qlgenerator (Quick Look generators)
- Command returned no files

## Concepts
- macOS App Extensions
- appex
- Quick Look generator
- qlgenerator

## Files
- `/Applications/MakerLook.app`

_Importance: 2 · Confidence: 1_
