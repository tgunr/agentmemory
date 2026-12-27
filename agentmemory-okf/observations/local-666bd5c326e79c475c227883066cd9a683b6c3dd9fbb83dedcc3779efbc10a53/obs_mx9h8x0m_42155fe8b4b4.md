---
type: CommandRun
title: Health checks for apple-all service and port 8443
description: Remote endpoint and backend listener validation
resource: agentmemory://observation/obs_mx9h8x0m_42155fe8b4b4
tags: ["HTTP status checks", "Music User Token", "reverse proxy", "port 8443 listener", "commandrun"]
timestamp: 2026-12-04T21:09:52.294377+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 4
confidence: 1
---
# Summary

The public apple-all index is reachable and returns 200, while the add-all API rejects the test request because no Music User Token was supplied. The backend process is listening locally on 127.0.0.1:8443, suggesting a reverse proxy fronts it.

## Facts
- curl GET https://pve.polymicro.net/apple-all/ returned HTTP 200
- curl POST https://pve.polymicro.net/apple-all/api/add-all returned HTTP 400 with {"error":"Missing Music User Token"}
- SSH ss on root@10.1.2.1 showed 127.0.0.1:8443 listening by MainThread pid 2816212

## Concepts
- HTTP status checks
- Music User Token
- reverse proxy
- port 8443 listener

_Importance: 4 · Confidence: 1_
