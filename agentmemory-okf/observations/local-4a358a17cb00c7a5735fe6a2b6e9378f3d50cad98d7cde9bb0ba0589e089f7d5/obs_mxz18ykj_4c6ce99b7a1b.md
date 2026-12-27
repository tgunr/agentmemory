---
type: CommandRun
title: Checked IP geolocation and YouTube embed playability
description: Terminal curl to ipinfo.io plus YouTube embed URL for video ieXn7Tb7IoA
resource: agentmemory://observation/obs_mxz18ykj_4c6ce99b7a1b
tags: ["IP geolocation via ipinfo.io", "YouTube embed playabilityStatus", "HTTP status checking with curl -w", "commandrun"]
timestamp: 2026-12-22T18:24:01.027845+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 2
confidence: 1
---
# Summary

The agent probed network and YouTube embed reachability via curl in a 1288ms command. It confirmed the public IP is a Tachus Fiber dynamic connection in Willis, Texas, and that the specific YouTube embed page responds with 200, though the embedded playability metadata was not present in the HTML response.

## Facts
- Public IP is 98.96.55.218, hostname 98-96-55-218.dyn.tachusfiber.net, org AS35847 Ezee Fiber
- Location: Willis, Texas, US (postal 77378, timezone America/Chicago, coords 30.4249,-95.4799)
- YouTube embed URL https://www.youtube.com/embed/ieXn7Tb7IoA returned HTTP 200
- The playabilityStatus grep output was empty, indicating no playabilityStatus match in the fetched embed page

## Concepts
- IP geolocation via ipinfo.io
- YouTube embed playabilityStatus
- HTTP status checking with curl -w

## Files
- `ipinfo.io/json`
- `www.youtube.com/embed/ieXn7Tb7IoA`

_Importance: 2 · Confidence: 1_
