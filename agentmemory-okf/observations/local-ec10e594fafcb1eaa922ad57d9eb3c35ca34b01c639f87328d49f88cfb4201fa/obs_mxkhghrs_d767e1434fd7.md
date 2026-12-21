---
type: Error
title: web_extract fails: Brave Search backend cannot extract URLs
description: Cron weather task blocked until an extract-capable backend is configured
resource: agentmemory://observation/obs_mxkhghrs_d767e1434fd7
tags: ["web_extract", "Brave Search backend", "extract_backend configuration", "Open-Meteo API", "weather forecast API", "cron job", "tool error", "error"]
timestamp: 2026-12-12T14:01:13.720648+00:00
source: agentmemory
session_id: local-ec10e594fafcb1eaa922ad57d9eb3c35ca34b01c639f87328d49f88cfb4201fa
importance: 5
confidence: 1
---
# Summary

A scheduled cron job attempted to fetch current and daily weather data from the Open-Meteo API for coordinates 30.39675, -95.4246 using web_extract. The call failed because the configured web backend is Brave Search (Free), which supports search only and not URL content extraction. The fix is to configure web.extract_backend to one of firecrawl, tavily, keenable, exa, or parallel; the cron weather task cannot succeed until then.

## Facts
- Tool web_extract returned status "error" (is_error=true) in 27ms with call_id call_uIFE7oAYZli5XCfOOUjgRnyy
- Error: "Brave Search (Free) is a search-only backend and cannot extract URL content"
- Remediation: set web.extract_backend to firecrawl, tavily, keenable, exa, or parallel
- Attempted URL: https://api.open-meteo.com/v1/forecast?latitude=30.39675&longitude=-95.4246&current=temperature_2m,weather_code,apparent_temperature&daily=temperature_2m_max,temperature_2m_min,precipitation_probability_max,weather_code&temperature_unit=fahrenheit&timezone=America%2FChicago&forecast_days=1
- Request parameters: char_limit 4000, single Open-Meteo forecast URL, Fahrenheit units, America/Chicago timezone, 1 forecast day
- Triggered from a cron task (task_id cron:a9b330e497a5:d332f37a93a3464f8913288e23967cf3)

## Concepts
- web_extract
- Brave Search backend
- extract_backend configuration
- Open-Meteo API
- weather forecast API
- cron job
- tool error

_Importance: 5 · Confidence: 1_
