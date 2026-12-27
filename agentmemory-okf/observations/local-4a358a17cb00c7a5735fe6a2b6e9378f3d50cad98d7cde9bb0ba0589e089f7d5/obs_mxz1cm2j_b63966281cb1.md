---
type: CommandRun
title: YouTube video metadata fetched via microformat parsing
description: execute_code scraped two YouTube watch pages and extracted playerMicroformatRenderer data
resource: agentmemory://observation/obs_mxz1cm2j_b63966281cb1
tags: ["YouTube scraping", "microformat parsing", "video metadata extraction", "commandrun"]
timestamp: 2026-12-22T18:26:51.451808+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 5
confidence: 1
---
# Summary

A Python script fetched YouTube watch pages for two video IDs using curl and extracted embedded microformat JSON containing video metadata such as title, channel, view count, length, and publish date. The first video's full metadata was captured successfully; the second was truncated but confirmed parseable. This demonstrates successful scraping of YouTube's server-rendered microformat data.

## Facts
- Tool: execute_code, duration 5205ms, status ok, no error
- Video IDs fetched: ieXn7Tb7IoA and AywQegBaKho
- Script used curl with Chrome user agent, searched HTML for "microformat" substring, printed ~2500 chars around match
- Video ieXn7Tb7IoA: title "On The Way Back Home (Album Version)", channel "Three Dog Night - Topic", length 255s, view count 158290, category Music, published 2018-12-12T01:43:35-08:00
- Video AywQegBaKho: microformat data found, output truncated in tool response

## Concepts
- YouTube scraping
- microformat parsing
- video metadata extraction

_Importance: 5 · Confidence: 1_
