---
type: Search
title: Search for dashboard auth and basic auth references in hermes-agent
description: Multi-pattern grep across codebase for dashboard auth providers and password env vars
resource: agentmemory://observation/obs_my1yfcv3_98c6e007a294
tags: ["dashboard auth", "basic auth plugin", "HERMES_DASHBOARD_BASIC_AUTH", "search"]
timestamp: 2026-12-24T19:28:19.167381+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 4
confidence: 1
---
# Summary

Explored the hermes-agent repository to locate dashboard authentication implementations and password-related environment variables. Dashboard auth spans a plugin system (nous, drain, basic, session_token) plus core hermes_cli modules, with basic auth configured through dashboard.basic_auth settings and HERMES_DASHBOARD_BASIC_AUTH_* env vars.

## Facts
- Files referencing dashboard_auth__basic or DashboardAuthProvider: hermes_cli/main_dashboard.py, hermes_cli/plugins_context.py, hermes_cli/main.py, hermes_cli/web_server.py, hermes_cli/dashboard_auth/{single_owner,refresh_singleflight,base,__init__,registry,middleware}.py, hermes_cli/webapp_sign_in.py, plugins/dashboard_auth/{nous,drain,_shared,basic,session_token}/__init__.py, plus tests
- HERMES_WEB_PASSWORD / HERMES_LOCAL_PASSWORD / basic_auth_password only matched in hermes_cli/dashboard_password.py:181 (Windows name-casing note)
- plugins/dashboard_auth/basic/__init__.py implements basic auth config loading via dashboard.basic_auth section with env overrides HERMES_DASHBOARD_BASIC_AUTH_USERNAME/SECRET
- Config conformance fixtures under plugins/config_backends/remote/vendor reference dashboard.basic_auth.password path

## Concepts
- dashboard auth
- basic auth plugin
- HERMES_DASHBOARD_BASIC_AUTH

## Files
- `hermes_cli/dashboard_password.py`
- `plugins/dashboard_auth/basic/__init__.py`
- `hermes_cli/web_server.py`

_Importance: 4 · Confidence: 1_
