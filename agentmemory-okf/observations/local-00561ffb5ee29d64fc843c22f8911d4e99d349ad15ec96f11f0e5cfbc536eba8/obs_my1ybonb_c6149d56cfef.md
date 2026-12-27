---
type: CommandRun
title: Inspect webapp password command implementation and docs
description: Ran grep and help checks in hermes-agent
resource: agentmemory://observation/obs_my1ybonb_c6149d56cfef
tags: ["webapp password", "scrypt password hash", "basic auth", "CLI help", "commandrun"]
timestamp: 2026-12-24T19:25:27.815763+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 4
confidence: 1
---
# Summary

The inspected command is a thin wrapper around dashboard_password.cmd_webapp_password. Its CLI help documents secure password handling and configuration storage, while no related documentation references were found in the searched website, docs, or README files.

## Facts
- _cmd_webapp_password in hermes_cli/subcommands/webapp.py delegates to cmd_webapp_password from hermes_cli.dashboard_password.
- No matching documentation references were found under website, docs, or README.md.
- hermes webapp password --help shows usage: hermes webapp password [-h] [--username USERNAME] [--password-stdin].
- The command sets gateway Webapp sign-in username and password, storing only an scrypt password hash in config.yaml under dashboard.basic_auth.
- It creates a signing secret when missing and reads the password from a hidden prompt or stdin via --password-stdin.
- Gateway restart is required to apply password changes.

## Concepts
- webapp password
- scrypt password hash
- basic auth
- CLI help

## Files
- `hermes_cli/subcommands/webapp.py`

_Importance: 4 · Confidence: 1_
