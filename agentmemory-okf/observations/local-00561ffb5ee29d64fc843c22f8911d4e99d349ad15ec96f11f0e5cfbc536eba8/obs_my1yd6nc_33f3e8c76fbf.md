---
type: CommandRun
title: Searched Hermes web password and config backup auth entries
description: Investigated HERMES_WEB_PASSWORD and basic_auth password locations
resource: agentmemory://observation/obs_my1yd6nc_33f3e8c76fbf
tags: ["Hermes webapp password", "basic_auth", "dashboard password", "config backup credentials", "commandrun"]
timestamp: 2026-12-24T19:26:37.800936+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 4
confidence: 1
---
# Summary

Ran repository and filesystem searches to locate web password handling and stored basic_auth credentials. The results identify relevant Hermes CLI files and numerous config backups containing password fields, with values redacted for safety.

## Facts
- git grep found HERMES_WEB_PASSWORD references in hermes_cli/config_defaults.py, hermes_cli/dashboard_password.py, hermes_cli/web_server.py, and hermes_cli/webapp_launcher.py
- hermes_cli/web_server.py line 982 documents setting a password via `hermes webapp password`
- Multiple ~/.hermes/config.yaml backup files contain basic_auth password entries; all values were redacted in output
- The third command targeted hermes_cli/web_server.py lines 960-1020, but its output was truncated in the observed result

## Concepts
- Hermes webapp password
- basic_auth
- dashboard password
- config backup credentials

## Files
- `hermes_cli/config_defaults.py`
- `hermes_cli/dashboard_password.py`
- `hermes_cli/web_server.py`
- `hermes_cli/webapp_launcher.py`
- `/home/davec/.hermes/config.yaml.bak*`

_Importance: 4 · Confidence: 1_
