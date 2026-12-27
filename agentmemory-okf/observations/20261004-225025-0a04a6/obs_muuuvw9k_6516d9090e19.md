---
type: FileRead
title: Read bootstrap.py (lines 1-45 of 707)
description: One-shot bootstrap launcher for Hermes Web UI
resource: agentmemory://observation/obs_muuuvw9k_6516d9090e19
tags: ["bootstrap launcher", "dotenv loading", "environment variables", "fileread"]
timestamp: 2026-10-05T06:15:42.101086+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 3
confidence: 1
---
# Summary

Read the first 45 lines of bootstrap.py, revealing imports, constants, and the start of _load_repo_dotenv which loads the repo .env file into os.environ with unconditional override semantics. The file is 707 lines total; remaining content not yet read.

## Facts
- File: /Users/davec/hermes-webui/bootstrap.py (707 lines, 28863 bytes)
- INSTALLER_URL = https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh
- REPO_ROOT = Path(__file__).resolve().parent
- _load_repo_dotenv() loads REPO_ROOT/.env into os.environ, mirroring start.sh "set -a; source .env"
- Variables set unconditionally so .env overrides shell environment
- ctl.sh sets HERMES_WEBUI_PRESERVE_ENV=1 when launcher values already resolved
- Only loads webui repo .env, not ~/.hermes/.env (server loads that independently)
- Does not handle "export FOO=bar" prefix in .env

## Concepts
- bootstrap launcher
- dotenv loading
- environment variables

## Files
- `/Users/davec/hermes-webui/bootstrap.py`

_Importance: 3 · Confidence: 1_
