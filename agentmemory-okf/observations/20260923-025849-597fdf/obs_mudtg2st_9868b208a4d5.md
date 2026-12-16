---
type: CommandRun
title: Extract external domains and search paths from JS bundle
description: Analyzing client.js for third-party integrations and API endpoints
resource: agentmemory://observation/obs_mudtg2st_9868b208a4d5
tags: ["third-party dependencies", "client-side routing", "regex extraction", "static asset analysis", "commandrun"]
timestamp: 2026-09-23T08:03:19.465459+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

The command performed regex extraction on a minified JavaScript bundle to identify external service dependencies and client-side routing patterns. This helps map out the application's third-party ecosystem and internal search functionality.

## Facts
- Identified third-party domains: pendo.io, zendesk.com, and livehelpnow.net
- Identified internal search routes: /search/advanced and /search/image
- Command executed against /tmp/client.e3858089cda0dd35946c.js

## Concepts
- third-party dependencies
- client-side routing
- regex extraction
- static asset analysis

## Files
- `/tmp/client.e3858089cda0dd35946c.js`

_Importance: 4 · Confidence: 1_
