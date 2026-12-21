---
type: CommandRun
title: QuickLook log search for invalid content type
description: macOS log show query for QuickLook thumbnail extension errors
resource: agentmemory://observation/obs_muh4gkud_7b00aef2ed6c
tags: ["macOS QuickLook", "log show predicate", "QuickLook thumbnails", "content type identifier", "Finder QuickLookSupport", "commandrun"]
timestamp: 2026-09-25T15:34:57.154270+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 3
confidence: 1
---
# Summary

A macOS QuickLook diagnostic log query was run to search for thumbnail/content-type errors. The only result was a Finder QuickLookSupport error about an invalid content type identifier, with the identifier redacted, so no broader matching context was available.

## Facts
- Ran a terminal command using log show with predicate subsystem == "com.apple.quicklook" for the last 20 minutes, filtered with case-insensitive rg patterns for makerlook, atomicgeese, prohibited filename extension, AssimpImporter, No extension found, and Invalid content type, then tail -n 80.
- Only one matching log line was returned.
- The line was from 2026-09-25 10:32:26.276561-0500, Error, process 515, Finder (QuickLookSupport), subsystem com.apple.quicklook:thumbnails.extensions, with message Invalid content type identifier [REDACTED].

## Concepts
- macOS QuickLook
- log show predicate
- QuickLook thumbnails
- content type identifier
- Finder QuickLookSupport

_Importance: 3 · Confidence: 1_
