---
type: discovery
title: Apache sites-enabled and agentmemory wrapper inspection
description: Checked whether agentmemory is exposed via Apache and how local wrapper resolves its REST URL
resource: agentmemory://observation/obs_mxvxy29f_d7ffa897ef38
tags: ["Apache reverse proxy", "agentmemory REST service", "port 3111", "discovery"]
timestamp: 2026-12-20T14:28:15.216827+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

Inspected the remote Apache configuration and local agentmemory hooks to determine how the agentmemory REST service is reached. Apache does not appear to proxy agentmemory on 3111; the wrapper instead expects a local service on localhost:3111 with a pve.local override to 10.1.2.1.

## Facts
- Apache sites-enabled on 10.1.2.1 lists polymicro.net.conf and related configs, but no site references port 3111 or agentmemory.
- agentmemory-wrapper.sh defaults REST_URL to http://localhost:3111 and remaps pve.local to 10.1.2.1.
- agentmemory-wrapper.sh checks TCP 3111 via lsof and health-checks localhost:3111/agentmemory/livez.
- Hooks directory contains wrapper, standalone, stop, session, and mirror scripts.

## Concepts
- Apache reverse proxy
- agentmemory REST service
- port 3111

## Files
- `/Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh`

_Importance: 4 · Confidence: 1_
