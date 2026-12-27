---
type: CommandRun
title: Probed public site docroot via probe files
description: carltoncrafted.com diagnostic curl checks
resource: agentmemory://observation/obs_mx8z4n52_9bdbcf7a0761
tags: ["web server docroot probing", "Apache HTTP server", "HTTP 404 vs 200 response", "commandrun"]
timestamp: 2026-12-04T12:42:39.782325+00:00
source: agentmemory
session_id: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6
importance: 5
confidence: 1
---
# Summary

Ran a terminal probe to determine which docroot the public site carltoncrafted.com serves. The www probe 404'd while the alpha probe returned a marker string, indicating the alpha docroot/files are reachable on the public vhost. This identifies which content root the public site is currently serving.

## Facts
- Command curl'd https://carltoncrafted.com/zz-probe-www.txt and /zz-probe-alpha.txt with 15s timeout
- zz-probe-www.txt returned Apache 404 Not Found (Apache/2.4.68 Debian, port 443)
- zz-probe-alpha.txt returned body "ALPHASITES-PROBE-997266231", confirming it is served
- Exit code 0, no error; duration 68389 ms

## Concepts
- web server docroot probing
- Apache HTTP server
- HTTP 404 vs 200 response

## Files
- `https://carltoncrafted.com/zz-probe-www.txt`
- `https://carltoncrafted.com/zz-probe-alpha.txt`

_Importance: 5 · Confidence: 1_
