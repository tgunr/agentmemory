---
type: discovery
title: List NextCloud Calendars
description: Retrieved available calendars from NextCloud via MCP
resource: agentmemory://observation/obs_mw3m5k0s_afcf31f7ad64
tags: ["NextCloud", "CalDAV", "Calendar management", "discovery"]
timestamp: 2026-11-05T14:00:54.165489+00:00
source: agentmemory
session_id: local-fdb2decc6e9bdae7cfbd3b82c602bcfafaea29bef444d72b4ed91b255d85127f
importance: 3
confidence: 1
---
# Summary

The system queried the NextCloud calendar service to identify available calendars. This provides the necessary DAV paths for future calendar manipulation tasks.

## Facts
- Found 2 calendars: "Personal" and "Contact birthdays"
- Personal calendar path: /remote.php/dav/calendars/davec/personal/
- Personal calendar is writable by owner 'davec'
- Contact birthdays calendar is read-only

## Concepts
- NextCloud
- CalDAV
- Calendar management

_Importance: 3 · Confidence: 1_
