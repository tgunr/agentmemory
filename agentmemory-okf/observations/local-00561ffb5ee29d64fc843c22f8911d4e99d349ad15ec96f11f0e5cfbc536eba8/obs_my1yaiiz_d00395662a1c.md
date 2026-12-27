---
type: CommandRun
title: Inspected webapp CLI subcommands and auth-related files
description: Reviewed hermes_cli/subcommands/webapp.py and searched for webapp/auth modules
resource: agentmemory://observation/obs_my1yaiiz_d00395662a1c
tags: ["webapp CLI", "basic auth", "scrypt password hash", "OAuth registration", "commandrun"]
timestamp: 2026-12-24T19:24:33.227535+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 5
confidence: 1
---
# Summary

The inspection exposed the webapp CLI registration and password-management flows. The password command updates dashboard.basic_auth as an scrypt hash and can read credentials interactively or via stdin for automation. Gateway restart is required to apply password changes.

## Facts
- webapp register subcommand supports --lan, --public-url, --redirect-uri, --name, and --portal-url registration targets.
- webapp password subcommand sets or changes the Webapp username and password.
- Password storage uses an scrypt password hash in config.yaml under dashboard.basic_auth.
- Password input comes from a hidden prompt or --password-stdin; it is never accepted from the command line.
- Webapp-related modules include doctor_web_surface.py, main_web_build.py, webapp_access.py, webapp_launcher.py, and webapp_page_policy.py.
- A signing secret is created when missing.

## Concepts
- webapp CLI
- basic auth
- scrypt password hash
- OAuth registration

## Files
- `hermes_cli/subcommands/webapp.py`
- `hermes_cli/webapp_access.py`
- `hermes_cli/webapp_launcher.py`
- `hermes_cli/webapp_page_policy.py`

_Importance: 5 · Confidence: 1_
