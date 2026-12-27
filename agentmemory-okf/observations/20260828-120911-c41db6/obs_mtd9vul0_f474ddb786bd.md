---
type: FileRead
title: Read connection-switcher sidebar component lines 118-137
description: Inspecting desktop chat sidebar connection switcher behavior
resource: agentmemory://observation/obs_mtd9vul0_f474ddb786bd
tags: ["React component", "keydown event listener", "escape key handling", "connection switching", "error notification", "haptic feedback", "fileread"]
timestamp: 2026-08-28T18:16:00.657856+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 2
confidence: 1
---
# Summary

The read focused on the connection switcher's escape handling and connection-selection logic. It shows that the component hides itself for single-connection cases and wraps switching failures in an error notification.

## Facts
- The read covered lines 118-137 of /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx, a 338-line, 12179-byte file.
- A keydown listener with capture: true closes a menu on Escape, and cleanup removes it with the same options when menuOpen changes.
- The component returns null when there is one or fewer connections.
- Choosing a connection triggers a haptic selection, locates the connection by id, calls selectConnection, and on error calls notifyError with the translated switchConnectionFailed message using the connection label or id.

## Concepts
- React component
- keydown event listener
- escape key handling
- connection switching
- error notification
- haptic feedback

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 2 · Confidence: 1_
