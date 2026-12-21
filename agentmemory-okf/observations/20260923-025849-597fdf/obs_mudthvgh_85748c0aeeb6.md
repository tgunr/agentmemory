---
type: CommandRun
title: Analyze client JS bundle for API endpoint patterns
description: Ran Python regex scan on /tmp/client.e3858089cda0dd35946c.js to find network call patterns
resource: agentmemory://observation/obs_mudthvgh_85748c0aeeb6
tags: ["client-side API analysis", "fetch API", "JavaScript bundle inspection", "endpoint discovery", "commandrun"]
timestamp: 2026-09-23T08:04:43.262071+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A Python script scanned a minified client JS file to determine how the app decides its API backend. The bundle uses fetch() (3 calls) rather than XMLHttpRequest, references .host and .origin properties (2 each), and makes POST requests. Two search API paths were identified: /search/image and /search/advanced.

## Facts
- Found 1 .ajax call, 0 XMLHttpRequest, 3 fetch() calls in the bundle
- Found 2 .host and 2 .origin references indicating hostname resolution logic
- method:"POST" is used for requests
- Discovered search endpoints: /search/image and /search/advanced

## Concepts
- client-side API analysis
- fetch API
- JavaScript bundle inspection
- endpoint discovery

## Files
- `/tmp/client.e3858089cda0dd35946c.js`

_Importance: 4 · Confidence: 1_
