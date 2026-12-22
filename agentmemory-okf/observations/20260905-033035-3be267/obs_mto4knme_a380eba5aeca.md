---
type: FileRead
title: Merge conflict in hermes_subprocess_env env sanitization
description: Reading /Users/davec/.hermes/hermes-agent/tools/environments/local.py lines 305-354
resource: agentmemory://observation/obs_mto4knme_a380eba5aeca
tags: ["git merge conflict", "environment variable sanitization", "subprocess env", "PYTHONPATH/VIRTUAL_ENV stripping", "fileread"]
timestamp: 2026-09-05T08:32:48.275377+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 6
confidence: 1
---
# Summary

A read_file operation on local.py surfaced an unresolved git merge conflict in hermes_subprocess_env, which sanitizes environment variables for spawned subprocesses. The conflict represents two divergent implementations: HEAD explicitly removes PYTHONPATH/VIRTUAL_ENV to prevent wrong interpreter site-packages from leaking (relevant for uvx/uv-managed tools like browser-use), while origin/main uses set-based stripping. This is security-relevant code controlling which credentials and internal secrets reach child processes.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tools/environments/local.py (865 lines, 40818 bytes)
- Function: hermes_subprocess_env(*, inherit_credentials: bool = False) -> dict[str, str]
- Unresolved git merge conflict between HEAD and origin/main in lines 315-345
- HEAD branch explicitly pops PYTHONPATH and VIRTUAL_ENV before stripping keys; origin/main uses set union of _ALWAYS_STRIP_KEYS and plugin strip keys
- Both branches strip _HERMES_PROVIDER_ENV_FORCE_PREFIX keys and _is_hermes_internal_secret keys unconditionally
- Tier 2 provider/tool blocklist applied only when inherit_credentials is False
- Purpose: sanitized env for non-terminal spawn surface (browser, ACP/CLI executors, computer-use driver, TUI Node host)
- Content truncated; offset 355 needed to continue reading

## Concepts
- git merge conflict
- environment variable sanitization
- subprocess env
- PYTHONPATH/VIRTUAL_ENV stripping

## Files
- `/Users/davec/.hermes/hermes-agent/tools/environments/local.py`

_Importance: 6 · Confidence: 1_
