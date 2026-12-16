---
type: CommandRun
title: Inspect pro.local environment and hermes-agent source
description: Remote execution via SSH to verify version, git state, and code usage
resource: agentmemory://observation/obs_mtd4mhqy_a456cba27a61
tags: ["remote environment audit", "git commit verification", "desktop app versioning", "source code usage analysis", "commandrun"]
timestamp: 2026-08-28T15:48:46.040689+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

The agent executed a remote command on pro.local to audit the deployed Hermes desktop version. It confirmed the version, the specific git commit of the agent source, and verified that ConnectionSwitcher is not being used in the desktop application source.

## Facts
- Hermes.app version: 0.0.1
- Git commit: 1bbb6e5bc (2026-08-25): docs(skill): troubleshoot stale web_extract pages — cache carveouts + cache_exempt_hosts
- ConnectionSwitcher component is not used in apps/desktop/src of the current hermes-agent source
- Running application located at /Applications/Hermes.app

## Concepts
- remote environment audit
- git commit verification
- desktop app versioning
- source code usage analysis

## Files
- `/Applications/Hermes.app`
- `~/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_
