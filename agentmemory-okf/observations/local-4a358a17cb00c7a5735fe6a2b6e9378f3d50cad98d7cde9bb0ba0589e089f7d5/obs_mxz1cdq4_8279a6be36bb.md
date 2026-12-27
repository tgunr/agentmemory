---
type: CommandRun
title: YouTube video availability probe via HTML scraping
description: Fetched watch pages for two video IDs and scanned for restriction indicators
resource: agentmemory://observation/obs_mxz1cdq4_8279a6be36bb
tags: ["YouTube availability scraping", "HTML keyword scanning", "age restriction detection", "geoblocking detection", "commandrun"]
timestamp: 2026-12-22T18:26:40.636077+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 5
confidence: 1
---
# Summary

Ran an inline Python script that fetched YouTube watch pages for two video IDs and counted availability-related keywords in the HTML. Both videos show high counts of "age", "private", "blocked", and "Premium" mentions, suggesting age/region/premium restrictions, but no explicit alert renderer or sign-in wall was detected. This is reconnaissance to determine whether the videos are accessible or restricted.

## Facts
- Executed Python via execute_code; duration 6473ms, exit code 0, no error
- Video ieXn7Tb7IoA: HTML 1,278,726 bytes; "unavailable" 22, "age" 1,106, "private" 32, "blocked" 13, "Premium" 104, "country" 6, "is not available" 1
- Video AywQegBaKho: HTML 1,324,005 bytes; "unavailable" 20, "age" 1,201, "private" 32, "blocked" 13, "Premium" 120, "country" 3, "is not available" 0
- Both videos: "Sign in to confirm" 0, no "alertWithButtonRenderer" match, no "reason" match in ytInitialData
- Used curl with Chrome user agent, hl=en, gl=US parameters

## Concepts
- YouTube availability scraping
- HTML keyword scanning
- age restriction detection
- geoblocking detection

_Importance: 5 · Confidence: 1_
