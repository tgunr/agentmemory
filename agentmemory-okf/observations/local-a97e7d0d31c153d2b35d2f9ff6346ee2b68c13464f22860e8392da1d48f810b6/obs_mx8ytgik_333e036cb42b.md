---
type: CommandRun
title: SSH curl diagnostic returns 404 for all carltoncrafted.com endpoints
description: Testing panel assets and gallery on localhost via --resolve
resource: agentmemory://observation/obs_mx8ytgik_333e036cb42b
tags: ["curl HTTP diagnostics", "SSH remote command execution", "--resolve DNS override", "HTTP 404 not found", "commandrun"]
timestamp: 2026-12-04T12:33:57.980742+00:00
source: agentmemory
session_id: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6
importance: 3
confidence: 1
---
# Summary

A diagnostic SSH command probed four carltoncrafted.com URL paths by resolving the domain to localhost via curl --resolve. All four targets (thumbnail PNG, source DXF, manifest JSON, and gallery PHP) returned HTTP 404, indicating the files or routes are missing or not served on the local target.

## Facts
- SSH command executed on root@10.1.2.1 using curl to probe four carltoncrafted.com URLs
- All requests used --resolve carltoncrafted.com:443:127.0.0.1 and -k to target localhost
- thumb: /panels/thumbs/Geometric/1.dxf.png returned HTTP 404 text/html 321B
- source: /panels/source/Geometric/1.dxf returned HTTP 404 text/html 321B
- manifest: /panels/manifest.json returned HTTP 404 text/html
- gallery(php): /designs/ returned HTTP 404
- Command completed in 335ms with exit code 0 and no error

## Concepts
- curl HTTP diagnostics
- SSH remote command execution
- --resolve DNS override
- HTTP 404 not found

_Importance: 3 · Confidence: 1_
