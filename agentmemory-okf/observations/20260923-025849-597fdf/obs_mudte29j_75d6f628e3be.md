---
type: CommandRun
title: Downloaded vinelink.com JS and extracted URLs
description: Reconnaissance of main-AOPPEV3X.js for domain and API references
resource: agentmemory://observation/obs_mudte29j_75d6f628e3be
tags: ["JavaScript bundle reconnaissance", "API endpoint extraction", "curl HTTP download", "commandrun"]
timestamp: 2026-09-23T08:01:45.461133+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

Fetched the main VINELink JavaScript bundle and searched it for external vinelink domains and API paths. Only the base domain appeared; no API endpoints were extracted, suggesting endpoint strings may be constructed dynamically or obfuscated.

## Facts
- Downloaded https://www.vinelink.com/main-AOPPEV3X.js via curl with Mozilla/5.0 Chrome/126 user agent
- HTTP 200 response, 1316582 bytes saved to /tmp/vine_main.js
- Only one vinelink domain URL found in JS: https://www.vinelink.com/
- No /api/ endpoint strings found in the JavaScript file

## Concepts
- JavaScript bundle reconnaissance
- API endpoint extraction
- curl HTTP download

## Files
- `/tmp/vine_main.js`

_Importance: 5 · Confidence: 1_
