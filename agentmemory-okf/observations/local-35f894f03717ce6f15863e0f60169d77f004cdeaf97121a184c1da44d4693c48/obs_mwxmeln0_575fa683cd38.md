---
type: discovery
title: List NextCloud Calendars
description: Querying available calendars via MCP NextCloud tool
resource: agentmemory://observation/obs_mwxmeln0_575fa683cd38
tags: ["NextCloud", "WebDAV", "Calendar API", "discovery"]
timestamp: 2026-11-26T14:01:01.452957+00:00
source: agentmemory
session_id: local-35f894f03717ce6f15863e0f60169d77f004cdeaf97121a184c1da44d4693c48
importance: 3
confidence: 1
---
# Summary

The agent successfully retrieved the list of available calendars from the NextCloud instance. This provides the necessary paths and permissions for subsequent calendar event management operations.

## Facts
- Found two calendars: 'Personal' and 'Contact birthdays'
- 'Personal' calendar is writable and owned by 'davec'
- 'Contact birthdays' calendar is read-only
- Calendar paths follow WebDAV format: /remote.php/dav/calendars/...

## Concepts
- NextCloud
- WebDAV
- Calendar API

## Files
- `/remote.php/dav/calendars/davec/personal/`
- `/remote.php/dav/calendars/davec/contact_birthdays/`

_Importance: 3 · Confidence: 1_
