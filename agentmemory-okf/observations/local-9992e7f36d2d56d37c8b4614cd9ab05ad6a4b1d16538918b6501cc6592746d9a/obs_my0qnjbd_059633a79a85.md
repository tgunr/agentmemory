---
type: CommandRun
title: Cron: fetch weather.gov point data and locate calendar configs
description: Weather API point lookup for 30.3119,-95.4561 plus calendar source discovery
resource: agentmemory://observation/obs_my0qnjbd_059633a79a85
tags: ["NWS weather.gov API", "Evolution calendar sources", "cron task", "commandrun"]
timestamp: 2026-12-23T23:02:57.673952+00:00
source: agentmemory
session_id: local-9992e7f36d2d56d37c8b4614cd9ab05ad6a4b1d16538918b6501cc6592746d9a
importance: 3
confidence: 1
---
# Summary

A cron job queried the NWS points endpoint for coordinates 30.3119,-95.4561 and confirmed the API responds with location context. It also scanned config directories for calendar-related files, finding only Evolution's birthdays and system-calendar sources; khal and vdirsyncer configs were absent.

## Facts
- curl to https://api.weather.gov/points/30.3119,-95.4561 returned valid JSON with geo context (city/state fields)
- Coordinates 30.3119,-95.4561 resolve to a US location served by weather.gov
- grep found two Evolution calendar source files: ~/.config/evolution/sources/birthdays.source and ~/.config/evolution/sources/system-calendar.source
- No khal or vdirsyncer config files matched the calendar search
- Command completed successfully (exit_code 0) in 654ms

## Concepts
- NWS weather.gov API
- Evolution calendar sources
- cron task

## Files
- `/home/davec/.config/evolution/sources/birthdays.source`
- `/home/davec/.config/evolution/sources/system-calendar.source`

_Importance: 3 · Confidence: 1_
