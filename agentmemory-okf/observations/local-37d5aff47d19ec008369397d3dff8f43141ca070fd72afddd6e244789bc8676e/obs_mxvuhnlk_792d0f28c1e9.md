---
type: discovery
title: Hermes API server config and port check
description: Verified config file and listener status for Hermes extension/API
resource: agentmemory://observation/obs_mxvuhnlk_792d0f28c1e9
tags: ["Hermes configuration", "API server", "port health check", "servicio API", "discovery"]
timestamp: 2026-12-20T12:51:30.869365+00:00
source: agentmemory
session_id: local-37d5aff47d19ec008369397d3dff8f43141ca070fd72afddd6e244789bc8676e
importance: 3
confidence: 1
---
# Summary

Searched ~/.hermes/config.yaml for api_server, api-server, or extension references and found none. Then checked whether a service is listening on port 8642 at localhost and confirmed no listener exists, indicating the Hermes API server is neither configured nor running.

## Facts
- grep -rn -i -E "api_server|api-server|extension" ~/.hermes/config.yaml returned no matches
- curl -s -m 2 http://127.0.0.1:8642/health failed with "no listener on 8642"
- No API server or extension configuration found in ~/.hermes/config.yaml
- No service is listening on localhost port 8642

## Concepts
- Hermes configuration
- API server
- port health check
- servicio API

## Files
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
