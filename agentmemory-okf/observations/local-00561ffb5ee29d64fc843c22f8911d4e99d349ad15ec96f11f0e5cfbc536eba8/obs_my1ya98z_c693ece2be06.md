---
type: CommandRun
title: Search basic_auth references and inspect repository layout
description: Ran git status, directory listing, and a recursive grep for basic_auth
resource: agentmemory://observation/obs_my1ya98z_c693ece2be06
tags: ["basic auth", "dashboard password", "git status", "repository layout", "commandrun"]
timestamp: 2026-12-24T19:24:21.203637+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 3
confidence: 1
---
# Summary

The command inspected repository state and located dashboard/basic-auth related code. The relevant implementation centers on `hermes_cli/dashboard_password.py`, with additional references in dashboard startup and credential handling code.

## Facts
- Git short status produced no visible output, suggesting a clean working tree.
- The `apps/` directory contains bootstrap-installer, desktop, docs, and shared.
- The `web/` directory contains AGENTS.md, index.html, node_modules, package.json, public, src, tsconfig files, vite.config.ts, and vitest.config.ts.
- Grep found `basic_auth` references in `hermes_cli/main_dashboard.py`, `hermes_cli/config_credential_values.py`, `hermes_cli/git_credentials.py`, and `hermes_cli/dashboard_password.py`.
- `dashboard_password.py` stores scrypt-hashed `dashboard.basic_auth` credentials and handles managed/pinned overrides.

## Concepts
- basic auth
- dashboard password
- git status
- repository layout

## Files
- `hermes_cli/dashboard_password.py`
- `hermes_cli/main_dashboard.py`
- `hermes_cli/config_credential_values.py`
- `hermes_cli/git_credentials.py`

_Importance: 3 · Confidence: 1_
