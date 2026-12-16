---
type: discovery
title: List NextCloud Calendars
description: Fetched available calendars from NextCloud via MCP
resource: agentmemory://observation/obs_mw53qb8e_fb30e4cdb369
tags: ["NextCloud", "CalDAV", "Calendar management", "discovery"]
timestamp: 2026-11-06T15:00:42.202508+00:00
source: agentmemory
session_id: local-3356654689a52a1b76355301f2a69e4e42625559c9dbb6509d5829d74b105e49
importance: 2
confidence: 1
---
# Summary

The system successfully queried the NextCloud instance to list available calendars. This identifies the 'Personal' calendar as a valid target for task or event management operations.

## Facts
- Found 1 calendar: Personal
- Calendar ID: 2
- Calendar URI: personal
- Owner: davec (principals/users/davec)
- Path: /remote.php/dav/calendars/davec/personal/
- Writable status: true

## Concepts
- NextCloud
- CalDAV
- Calendar management

## Files
- `/remote.php/dav/calendars/davec/personal/`

_Importance: 2 · Confidence: 1_
