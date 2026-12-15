---
type: discovery
title: List NextCloud Calendars
description: Retrieved available calendar resources from NextCloud
resource: agentmemory://observation/obs_mw51l48j_911a56dc7cf8
tags: ["NextCloud", "CalDAV", "calendar management", "discovery"]
timestamp: 2026-11-06T14:00:40.622441+00:00
source: agentmemory
session_id: local-95ddbdded5e61bd4eee57341ad6115106f5d8158af041a4de3aa18a3a098acbd
importance: 2
confidence: 1
---
# Summary

The tool successfully queried the NextCloud calendar list. This identifies the available calendar endpoints and their permission levels for future scheduling or event management tasks.

## Facts
- Found 2 calendars: "Personal" and "Contact birthdays"
- Personal calendar path: /remote.php/dav/calendars/davec/personal/
- Personal calendar is writable
- Contact birthdays calendar is read-only (writable: false)
- Owner for both is "davec"

## Concepts
- NextCloud
- CalDAV
- calendar management

_Importance: 2 · Confidence: 1_
