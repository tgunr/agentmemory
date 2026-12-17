---
type: discovery
title: List NextCloud calendars
description: Retrieving available calendar resources via NextCloud MCP
resource: agentmemory://observation/obs_mw5tfy59_058a08c3a0bd
tags: ["NextCloud", "DAV", "calendar management", "discovery"]
timestamp: 2026-11-07T03:00:28.697171+00:00
source: agentmemory
session_id: local-60ceedbd36fa2998e7dc024b8f63bcb01197b3273ce326b21fe8b34e98b62160
importance: 3
confidence: 1
---
# Summary

The tool call successfully retrieved the list of available calendars from the NextCloud instance. This identifies the specific DAV paths required for future calendar operations.

## Facts
- Two calendars found: 'Personal' and 'Contact birthdays'
- Personal calendar path: /remote.php/dav/calendars/davec/personal/
- Personal calendar is writable by owner 'davec'
- Contact birthdays calendar path: /remote.php/dav/calendars/davec/contact_birthdays/
- Contact birthdays calendar is read-only

## Concepts
- NextCloud
- DAV
- calendar management

## Files
- `/remote.php/dav/calendars/davec/personal/`
- `/remote.php/dav/calendars/davec/contact_birthdays/`

_Importance: 3 · Confidence: 1_
