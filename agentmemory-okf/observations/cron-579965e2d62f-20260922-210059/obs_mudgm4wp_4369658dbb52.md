---
type: Error
title: web_extract failed due to backend limitation
description: Attempted to extract content from weather.gov URL
resource: agentmemory://observation/obs_mudgm4wp_4369658dbb52
tags: ["web extraction backend", "API configuration", "scraping limitation", "error"]
timestamp: 2026-09-23T02:04:07.124317+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260922_210059
importance: 3
confidence: 1
---
# Summary

The attempt to scrape weather data from a specific NOAA URL failed because the current Brave Search backend does not support full URL content extraction. This identifies a configuration requirement for the web extraction tool to function for this task.

## Facts
- Tool web_extract failed with success: false
- Error: Brave Search (Free) is restricted to search-only operations
- Extraction requires configuring web.extract_backend to firecrawl, tavily, keenable, exa, or parallel

## Concepts
- web extraction backend
- API configuration
- scraping limitation

_Importance: 3 · Confidence: 1_
