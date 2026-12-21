---
type: CommandRun
title: Fetch Austin TX weather via wttr.in curl
description: Queried current conditions using wttr.in format strings
resource: agentmemory://observation/obs_mudgmln4_8423c088471c
tags: ["curl", "wttr.in API", "weather query", "format string", "commandrun"]
timestamp: 2026-09-23T02:04:28.810977+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260922_210059
importance: 2
confidence: 1
---
# Summary

A terminal command fetched weather for Austin, TX from wttr.in using plain and custom format strings. Current conditions returned 87°F and partly cloudy; the %b humidity placeholder did not resolve, suggesting an unsupported or incorrect format code.

## Facts
- Command used curl against https://wttr.in/Austin,TX with three queries
- Result: 87°F, Partly Cloudy, partly cloudy emoji 🌤️
- The %b format placeholder was not substituted and returned literally
- Exit code 0; no errors

## Concepts
- curl
- wttr.in API
- weather query
- format string

_Importance: 2 · Confidence: 1_
