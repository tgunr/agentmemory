---
type: discovery
title: List NextCloud Calendars
description: Retrieving available calendar resources from NextCloud
resource: agentmemory://observation/obs_mw6h0j5v_c1afa294df8d
tags: ["NextCloud", "DAV", "Calendar API", "discovery"]
timestamp: 2026-11-07T14:00:20.223014+00:00
source: agentmemory
session_id: local-1b7166da4a86c4b067c2593ddd740dfc4816cd29cc53ac4dc5aaa95822caa66f
importance: 3
confidence: 1
---
# Summary

The agent queried the NextCloud calendar service to identify existing calendar objects. This provides the necessary DAV paths for subsequent calendar event operations.

## Facts
- Found two calendars: "Personal" and "Contact birthdays"
- Personal calendar path: /remote.php/dav/calendars/davec/personal/
- Personal calendar is writable by owner 'davec'
- Contact birthdays calendar is read-only

## Concepts
- NextCloud
- DAV
- Calendar API

_Importance: 3 · Confidence: 1_
