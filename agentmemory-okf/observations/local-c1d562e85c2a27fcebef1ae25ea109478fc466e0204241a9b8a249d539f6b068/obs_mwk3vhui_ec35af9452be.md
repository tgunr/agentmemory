---
type: discovery
title: List NextCloud Calendars
description: Retrieving available calendar resources from NextCloud
resource: agentmemory://observation/obs_mwk3vhui_ec35af9452be
tags: ["NextCloud", "CalDAV", "calendar management", "discovery"]
timestamp: 2026-11-17T03:01:16.694557+00:00
source: agentmemory
session_id: local-c1d562e85c2a27fcebef1ae25ea109478fc466e0204241a9b8a249d539f6b068
importance: 3
confidence: 1
---
# Summary

The tool successfully listed the user's NextCloud calendars. This provides the necessary DAV paths for subsequent calendar operations like event creation or reading.

## Facts
- Two calendars found: "Personal" and "Contact birthdays"
- Personal calendar is writable by owner "davec"
- Contact birthdays calendar is read-only
- Personal calendar path: /remote.php/dav/calendars/davec/personal/

## Concepts
- NextCloud
- CalDAV
- calendar management

## Files
- `/remote.php/dav/calendars/davec/personal/`
- `/remote.php/dav/calendars/davec/contact_birthdays/`

_Importance: 3 · Confidence: 1_
