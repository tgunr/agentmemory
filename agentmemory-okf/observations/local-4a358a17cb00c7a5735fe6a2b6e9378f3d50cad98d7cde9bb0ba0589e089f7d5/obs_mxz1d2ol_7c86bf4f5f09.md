---
type: CommandRun
title: YouTube video availability probe via HTML scraping
description: execute_code tool checked 11 YouTube video IDs for playability status
resource: agentmemory://observation/obs_mxz1d2ol_7c86bf4f5f09
tags: ["YouTube scraping", "video availability check", "regex HTML parsing", "curl user-agent", "commandrun"]
timestamp: 2026-12-22T18:27:12.981922+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 4
confidence: 1
---
# Summary

A Python script probed 11 YouTube video IDs by scraping watch page HTML with curl and regex to determine playability. All 10 videos flagged as failing are unplayable, unlisted, and have no available countries, while the 2 ok videos are playable, listed, and geo-available. This confirms which videos are inaccessible versus working for the user's media collection.

## Facts
- 10 video IDs in the "failing" list all returned status UNPLAYABLE, isUnlisted true, availableCountries empty
- 2 video IDs in the "ok" list returned status OK, isUnlisted false, availableCountries present
- Code uses curl with a Chrome user agent to fetch https://www.youtube.com/watch?v={VID}&hl=en&gl=US
- Status parsed with regex "status":"([A-Z_]+)", unlisted with "isUnlisted":(true|false), countries with "availableAddresses":[
- Execution completed in 8.7 seconds with exit code 0 and no errors

## Concepts
- YouTube scraping
- video availability check
- regex HTML parsing
- curl user-agent

_Importance: 4 · Confidence: 1_
