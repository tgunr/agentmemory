---
type: CommandRun
title: Failed web extraction of AccuWeather URL
description: Brave Search backend is search-only and cannot extract content
resource: agentmemory://observation/obs_mudgm79j_5ca4df3d5ce0
tags: ["web content extraction", "search-only backend", "URL scraping", "commandrun"]
timestamp: 2026-09-23T02:04:10.179512+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260922_210059
importance: 2
confidence: 1
---
# Summary

A web_extract call targeting an AccuWeather Austin forecast page failed because the configured Brave Search (Free) backend only supports search, not content extraction. The error instructs to set web.extract_backend to one of firecrawl, tavily, keenable, exa, or parallel. No weather data was retrieved from the page.

## Facts
- Target URL: https://www.accuweather.com/en/us/austin/78701/weather-tomorrow/351193
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested backends: firecrawl, tavily, keenable, exa, or parallel
- Configuration key: web.extract_backend
- No weather data was retrieved

## Concepts
- web content extraction
- search-only backend
- URL scraping

## Files
- `https://www.accuweather.com/en/us/austin/78701/weather-tomorrow/351193`

_Importance: 2 · Confidence: 1_
