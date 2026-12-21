---
type: CommandRun
title: Inspected client JS for fetch and window.location.host usage
description: Analysis of /tmp/client.e3858089cda0dd35946c.js for network calls and host-relative URL construction
resource: agentmemory://observation/obs_mudthzpw_c06b1382d9c8
tags: ["JavaScript bundle analysis", "fetch API", "WebSocket URL construction", "absolute URL construction", "minified code inspection", "commandrun"]
timestamp: 2026-09-23T08:04:48.784064+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

The agent inspected a minified browser client bundle to locate fetch calls and host-based URL construction. The results identify backend endpoints, a WebSocket path, and client-side download handling. This helps map client networking behavior and integration points.

## Facts
- Ran a Python regex scan over the minified client bundle /tmp/client.e3858089cda0dd35946c.js for fetch( occurrences and .host occurrences; command exited 0 with no error.
- Found a download flow that builds a URL from window.location.origin plus a path, calls fetch, checks ok, converts the response to a blob, and uses a created object URL in an iframe.
- Found a POST request to /cb/generate-triedata-url constructed with new URL using window.location.protocol and window.location.host; the JSON body includes instrumentNumber, description, pageCount, firstName, lastName, and emailAddress, and the code throws on a non-ok response.
- Found a WebSocket endpoint at wss://${window.location.host}/ws configured with forceReconnect true.
- Found fetch calls that set search params cid and ort to window.__ort before requesting t.href and parse the response text as JSON or raw text.
- Found live chat URL construction using /lhn/lcv.aspx with a generated query parameter and window.open with resizable scrollbars at width 500 and height 500.

## Concepts
- JavaScript bundle analysis
- fetch API
- WebSocket URL construction
- absolute URL construction
- minified code inspection

## Files
- `/tmp/client.e3858089cda0dd35946c.js`

_Importance: 4 · Confidence: 1_
