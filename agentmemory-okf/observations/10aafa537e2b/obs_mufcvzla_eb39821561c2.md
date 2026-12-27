---
type: Search
title: Grep for dashboard references in hermes_cli Python code
description: Searched HERMES_WEBUI/webui/dashboard across hermes_cli/*.py, excluding tests
resource: agentmemory://observation/obs_mufcvzla_eb39821561c2
tags: ["Hermes CLI dashboard integration", "dashboard auth provider registration", "launch-env scope", "search"]
timestamp: 2026-09-24T09:55:20.681085+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

A terminal grep searched the hermes_cli Python package for dashboard-related identifiers (HERMES_WEBUI, webui, dashboard), returning ~30 lines across five modules. The results show the dashboard is deeply integrated: it has its own profile resolution, launch-env scoping, credential preloading that skips prompts, a backend activation endpoint, and an auth provider registration system. This matters for understanding how CLI processes and dashboard processes share state and auth.

## Facts
- Command ran in ~/.hermes/hermes-agent, exit code 0
- Matches found in web_server_profiles.py: dashboard own profile, launch-env scope, get_secret on dashboard process environ
- Matches found in mcp_catalog.py: preloaded credentials from dashboard forms skip interactive prompts
- Matches found in plugins_activation.py: notifies dashboard backend at /api/dashboard/agent-plugins/activate
- Matches found in plugins.py: register_dashboard_auth_provider and DashboardAuthProvider registry references
- Matches found in gateway_multiplex_mode.py: dashboard scoping references

## Concepts
- Hermes CLI dashboard integration
- dashboard auth provider registration
- launch-env scope

## Files
- `hermes_cli/web_server_profiles.py`
- `hermes_cli/mcp_catalog.py`
- `hermes_cli/plugins_activation.py`
- `hermes_cli/gateway_multiplex_mode.py`
- `hermes_cli/plugins.py`

_Importance: 4 · Confidence: 1_
