---
type: CommandRun
title: Enumerate network resource URLs via browser performance entries
description: browser_exec on atomm.com listing non-asset requests to identify framework and third-party scripts
resource: agentmemory://observation/obs_mxkvka9z_1638ce150521
tags: ["browser automation", "performance.getEntriesByType", "network resource enumeration", "Nuxt.js", "Meta/Facebook pixel", "TikTok pixel", "web inspection", "commandrun"]
timestamp: 2026-12-12T20:36:05.255949+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 4
confidence: 1
---
# Summary

A browser automation script collected the page's network request list via the Performance API to map out what the site loads and with what frameworks/trackers. The results confirmed a Nuxt-based front end plus Meta and TikTok analytics pixels, useful for further inspection or scraping. The truncated output still captured the main CDN and third-party domains.

## Facts
- Executed in-browser JS using performance.getEntriesByType('resource') to list resource URLs, filtering out png/jpg/svg/css/woff/ico assets.
- Target site www.atomm.com is built with Nuxt.js, loading many hashed chunks under /_nuxt/ (e.g., C9dI9SxQ.js, cnfsMYm8.js, Dt_dVLVO.js).
- Static assets hosted on storage-us.atomm.com include Inter.woff2 font and Atommloading64.webp.
- Third-party trackers detected: Meta/Facebook pixel script (connect.facebook.net/en_US/fbevents.js) and TikTok pixel events.js with sdkid=DBTVRCJC77U4UD9J3MP0&lib=ttq.
- Tool output was truncated after listing the majority of Nuxt chunk filenames; execution succeeded with exit_code 0.

## Concepts
- browser automation
- performance.getEntriesByType
- network resource enumeration
- Nuxt.js
- Meta/Facebook pixel
- TikTok pixel
- web inspection

## Files
- `www.atomm.com`

_Importance: 4 · Confidence: 1_
