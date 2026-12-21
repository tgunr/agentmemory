---
type: CommandRun
title: Located sessions/sidebar endpoint and recents query parameter logic
description: Searched hermes-agent codebase via execute_code/grep for sidebar endpoint and recents params
resource: agentmemory://observation/obs_mvwrek2x_d43ce006e685
tags: ["FastAPI route definition", "query parameter scoping", "API endpoint investigation", "commandrun"]
timestamp: 2026-10-31T18:53:28.997446+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 4
confidence: 1
---
# Summary

An execute_code call ran grep searches to locate the /api/profiles/sessions/sidebar endpoint and its recents_profile/recents_exclude query parameters. The results show the route is defined in web_routers/profiles.py, with auth and method mappings in dashboard_auth/native_http.py, and that recents_profile acts as a single scope for the entire sidebar payload. This matters for understanding how sidebar data is filtered and authorized.

## Facts
- GET /api/profiles/sessions/sidebar route defined at hermes_cli/web_routers/profiles.py:523 via @sessions_router.get
- Endpoint signature accepts recents_profile: str = "all", recents_limit: int = 20, recents_exclude: str | None = None at profiles.py:526
- Docstring states recents_profile scopes the WHOLE payload, not just recents — the sidebar has one scope (profiles.py:533)
- native_http.py:91 maps 'sessions/sidebar' to auth scope 'recents_profile'; line 120 maps it to GET-only frozenset
- recents_exclude_list built by splitting recents_exclude on commas (profiles.py:542); used in subagent_listing_scope and slice_scope (profiles.py:545, 584)
- Relevant test files: test_profiles_sidebar_scope.py, test_profiles_sidebar_failed_load.py, test_browse_schema_drift.py

## Concepts
- FastAPI route definition
- query parameter scoping
- API endpoint investigation

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_routers/profiles.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/dashboard_auth/native_http.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_profiles_sidebar_scope.py`

_Importance: 4 · Confidence: 1_
