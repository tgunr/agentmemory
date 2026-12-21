---
type: CommandRun
title: Probed kofile publicsearch endpoints; /ep/search returns React app, /cb/search 404
description: Ran grep and curl probes from /tmp against montgomery.tx.publicsearch.us
resource: agentmemory://observation/obs_mudtj3rv_d59d50501de5
tags: ["endpoint probing", "htmx attributes", "React application", "publicsearch.us", "commandrun"]
timestamp: 2026-09-23T08:05:40.694540+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

Searched local HTML copies for htmx attributes and endpoint path hints, then probed two likely kofile search endpoints. The /ep/search endpoint is live and serves a React application, while /cb/search returns 404, narrowing the API surface for the publicsearch.us integration.

## Facts
- No hx-get or hx-post attributes found in ps.html or ps_q.html
- No /ep, /ws, /cb, or /api path references found in ps_q.html
- GET https://montgomery.tx.publicsearch.us/ep/search?q=west returned HTML with data-reactroot (React app)
- GET https://montgomery.tx.publicsearch.us/cb/search?q=west returned 404 Not Found
- SSH host 192.168.88.7 added to known_hosts

## Concepts
- endpoint probing
- htmx attributes
- React application
- publicsearch.us

## Files
- `/tmp/ps.html`
- `/tmp/ps_q.html`

_Importance: 5 · Confidence: 1_
