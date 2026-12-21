---
type: CommandRun
title: Scanned Hermes LevelDB for projectScope keys
description: Python search over /Users/davec/Library/Application Support/Hermes/Local Storage/leveldb
resource: agentmemory://observation/obs_muwg0l5c_6e8765d7a7e4
tags: ["LevelDB", "Hermes local storage", "manifest file scanning", "key-value store forensics", "commandrun"]
timestamp: 2026-10-06T08:54:59.084748+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 5
confidence: 1
---
# Summary

Ran a Python snippet to scan Hermes LevelDB storage files for the keys hermes.desktop.projectScope and sidebarProjectFilter, printing surrounding bytes. The output shows many projectScope entries in MANIFEST-000001, revealing adjacent keys such as workspace-cwd, workspaceNodeOpen, inflightTurnJournal.v1/v2, transcript-tail.v2, lastRoute.profile.develop, and zoomLevel, along with dated transcript tail identifiers. Output was truncated, so sidebarProjectFilter matches may exist in later data.

## Facts
- Searched LevelDB files for keys hermes.desktop.projectScope and sidebarProjectFilter, printing surrounding byte context
- Found hermes.desktop.projectScope entries in MANIFEST-000001 at offsets 37413, 37767, 128113, 128205, 128467, 139031, 139395, 139767, 139962, 140337, 1806673, 1812596, 1813663, 1813990, 1815234
- sidebarProjectFilter did not appear in the visible output; output was truncated
- Surrounding data references related keys: hermes.desktop.workspace-cwd, hermes.desktop.workspaceNodeOpen, hermes.desktop.inflightTurnJournal.v1/v2, hermes.transcript-tail.v2, hermes.desktop.lastRoute.profile.develop, hermes:desktop:zoomLevel, devtools://devtools
- transcript-tail.v2 entries include dated identifiers such as 20260929_130601_fe5560, 20260929_063744_ca6fb0, 20260929_150528_e8d109, 20260928_074606_6c31eb

## Concepts
- LevelDB
- Hermes local storage
- manifest file scanning
- key-value store forensics

## Files
- `/Users/davec/Library/Application Support/Hermes/Local Storage/leveldb/MANIFEST-000001`

_Importance: 5 · Confidence: 1_
