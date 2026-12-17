---
type: discovery
title: List NextCloud Calendars
description: Retrieved available calendar resources from NextCloud
resource: agentmemory://observation/obs_mwf3u2cz_3715952e6afa
tags: ["NextCloud", "DAV", "calendar API", "discovery"]
timestamp: 2026-11-13T15:01:19.086321+00:00
source: agentmemory
session_id: local-f213170afbbc5ff64297bfb655e250c9f92967a6cd65cb2d05a220aede24ed7a
importance: 3
confidence: 1
---
# Summary

The agent queried the NextCloud calendar service to identify available calendar paths. This provides the necessary DAV endpoints for future calendar manipulation or event reading tasks.

## Facts
- Found two calendars: 'Personal' and 'Contact birthdays'
- Personal calendar path: /remote.php/dav/calendars/davec/personal/
- Personal calendar is writable by user 'davec'
- Contact birthdays calendar is read-only (writable: false)

## Concepts
- NextCloud
- DAV
- calendar API

## Files
- `/remote.php/dav/calendars/davec/personal/`
- `/remote.php/dav/calendars/davec/contact_birthdays/`

_Importance: 3 · Confidence: 1_
