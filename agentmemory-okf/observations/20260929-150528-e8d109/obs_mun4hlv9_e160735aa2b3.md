---
type: FileRead
title: Read desktop app English i18n install/status strings
description: Lines 3183-3190 of /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
resource: agentmemory://observation/obs_mun4hlv9_e160735aa2b3
tags: ["i18n localization", "TypeScript translation strings", "desktop app UI text", "pluralization helper", "fileread"]
timestamp: 2026-09-29T20:22:22.193117+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 1
confidence: 1
---
# Summary

The agent read a truncated portion of the desktop app's English localization file to inspect install-device and session-status UI copy. The file is large, so continuing will require offset 3191 to see the remainder of the status helpers.

## Facts
- read_file was called on /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts with offset 3183 and limit 8.
- The result showed lines 3183-3190 and was truncated; total_lines is 5626 and file_size is 267191.
- The file exists, is not binary, and is not an image.
- Included strings are installDeviceDesc: This will install Hermes locally, then open a fresh session on this computer. Nothing is installed until you confirm. ; installDeviceConfirm: Install locally ; connectExistingInstead: Connect to existing instead.
- The chunk begins status.unread with pluralization: count === 1 ? '1 unread session' : `${count} unread sessions` and starts status.needsInput with needsInput: (count: number) =>.

## Concepts
- i18n localization
- TypeScript translation strings
- desktop app UI text
- pluralization helper

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 1 · Confidence: 1_
