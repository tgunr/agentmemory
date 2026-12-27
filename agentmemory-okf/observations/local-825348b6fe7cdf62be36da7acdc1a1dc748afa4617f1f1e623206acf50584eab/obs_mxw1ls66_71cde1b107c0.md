---
type: CommandRun
title: Inspected freefall config.py security boundaries for working-directory config
description: Ran sed and cat on freefall project config files
resource: agentmemory://observation/obs_mxw1ls66_71cde1b107c0
tags: ["configuration security", "untrusted config", "CWD_CONFIG_UNTRUSTED", "commandrun"]
timestamp: 2026-12-20T16:10:40.734888+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command inspected src/freefall/config.py and freefall.toml in the freefall project. The output shows the codebase caps config file size at 1 MiB and treats working-directory config files as untrusted, forbidding security-sensitive keys such as base_urls, keys, and key_envs. This matters because it defines the trust boundary for repository-bundled configuration.

## Facts
- Command ran in /Users/davec/Work/freefall, exit code 0, duration 724 ms
- src/freefall/config.py lines 70-90 define MAX_CONFIG_BYTES = 1024 * 1024 to cap config file reads
- CONFIG_PATHS checks ~/.config/freefall/config.toml then ./freefall.toml (CWD_CONFIG)
- CWD_CONFIG_UNTRUSTED is a frozenset including base_urls, keys, key_envs blocked from working-directory config
- Comment states working-directory config may not reroute API traffic, screen frames or voice (provider, stt, live_provider, grounder, decider), pick env var keys, weaken safety checks, or choose codex_bin
- User config and explicit --config path keep full trust; environment variables still apply

## Concepts
- configuration security
- untrusted config
- CWD_CONFIG_UNTRUSTED

## Files
- `src/freefall/config.py`
- `freefall.toml`

_Importance: 5 · Confidence: 1_
