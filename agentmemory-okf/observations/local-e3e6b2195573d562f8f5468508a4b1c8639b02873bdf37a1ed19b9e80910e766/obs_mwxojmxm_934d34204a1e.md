---
type: discovery
title: List NextCloud Calendars
description: Querying NextCloud MCP tool for available calendars
resource: agentmemory://observation/obs_mwxojmxm_934d34204a1e
tags: ["NextCloud", "WebDAV", "Calendar API", "discovery"]
timestamp: 2026-11-26T15:00:55.642440+00:00
source: agentmemory
session_id: local-e3e6b2195573d562f8f5468508a4b1c8639b02873bdf37a1ed19b9e80910e766
importance: 2
confidence: 1
---
# Summary

The agent successfully listed the calendars available on the NextCloud instance using the tasks_list_calendars tool. This identified the 'Personal' calendar as a valid target for subsequent calendar operations.

## Facts
- One calendar found: 'Personal'
- Calendar ID: 2
- Owner ID: davec
- Calendar path: /remote.php/dav/calendars/davec/personal/
- Calendar is writable: true

## Concepts
- NextCloud
- WebDAV
- Calendar API

_Importance: 2 · Confidence: 1_
