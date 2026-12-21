---
type: CommandRun
title: Reddit endpoint accessibility test for r/lasercutting
description: Tested old.reddit.com, www.reddit.com, and api.reddit.com JSON endpoints
resource: agentmemory://observation/obs_mxw1w2i0_72c5f7e65f6c
tags: ["Reddit API scraping", "curl HTTP requests", "endpoint availability testing", "commandrun"]
timestamp: 2026-12-20T16:18:40.680912+00:00
source: agentmemory
session_id: local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e
importance: 4
confidence: 1
---
# Summary

A terminal command tested whether Reddit's JSON endpoints for r/lasercutting are reachable, hitting old.reddit.com, www.reddit.com, and api.reddit.com. old.reddit.com redirected (302), while www.reddit.com and api.reddit.com returned HTML content but curl encountered write errors (error 23) when truncating output with head -c 300. This indicates the endpoints respond but may not be serving raw JSON as expected, or output piping interfered with curl's write handling.

## Facts
- Command used curl with user agent opportunity-scanner/0.1 (Hermes; +https://carltoncrafted.com) to fetch r/lasercutting new posts from three Reddit endpoints
- old.reddit.com returned HTTP 302 redirect
- www.reddit.com returned HTML body but curl failed with error 23 (failure writing output to destination)
- api.reddit.com returned HTML body but curl failed with error 23 (failure writing output to destination)
- Terminal exit code was 0 despite curl write errors; duration 672ms; task_id 9273a8a5-96c7-40d8-b696-41a70bc0fc68

## Concepts
- Reddit API scraping
- curl HTTP requests
- endpoint availability testing

## Files
- `/tmp`

_Importance: 4 · Confidence: 1_
