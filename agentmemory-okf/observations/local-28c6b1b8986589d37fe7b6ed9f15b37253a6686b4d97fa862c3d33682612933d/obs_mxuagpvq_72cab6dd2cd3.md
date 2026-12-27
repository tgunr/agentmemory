---
type: CommandRun
title: Counted lines and inspected route registration in API server files
description: Dynamic FastAPI router registration found; no decorator routes matched
resource: agentmemory://observation/obs_mxuagpvq_72cab6dd2cd3
tags: ["FastAPI routing", "dynamic route registration", "profile ingress", "commandrun"]
timestamp: 2026-12-19T10:43:08.678700+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 2
confidence: 1
---
# Summary

The command counted the three API server modules and searched api_server.py for route definitions. It found no decorator-style route declarations, only dynamic router.add_route calls, including profile-prefixed and catch-all profile ingress registration.

## Facts
- api_server.py has 3980 lines
- api_server_openai_routes.py has 1653 lines
- api_server_runs.py has 1624 lines
- The three files total 7257 lines
- grep in api_server.py returned only dynamic registration lines 3853-3857
- Routes are registered with self._app.router.add_route(method, path, handler)
- Profile-prefixed routes use self._app.router.add_route(method, f"/p/{profile}{path}", handler)
- A catch-all profile ingress route is registered as self._app.router.add_route("*", "/p/{profile}/{tail:.*}", self._handle_profile_ingress)

## Concepts
- FastAPI routing
- dynamic route registration
- profile ingress

## Files
- `gateway/platforms/api_server.py`
- `gateway/platforms/api_server_openai_routes.py`
- `gateway/platforms/api_server_runs.py`

_Importance: 2 · Confidence: 1_
