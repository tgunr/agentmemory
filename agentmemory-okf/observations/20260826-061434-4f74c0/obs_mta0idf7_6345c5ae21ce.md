---
type: Search
title: Search for configuration loading logic
description: Searching config.py for environment variable handling and path patterns
resource: agentmemory://observation/obs_mta0idf7_6345c5ae21ce
tags: ["environment variable denylist", "RCE prevention", "runtime configuration", "security gate", "search"]
timestamp: 2026-08-26T11:30:16.816876+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 7
confidence: 1
---
# Summary

The search identified the implementation of environment variable restrictions in config.py. This mechanism prevents users from overwriting critical system/runtime variables via the dashboard while still allowing specific integration credentials.

## Facts
- A denylist exists for environment variables to prevent RCE or runtime relocation via the dashboard.
- Denylisted variables include PATH, SHELL, BROWSER, EDITOR, VISUAL, PAGER, GIT_SSH_COMMAND, and GIT_EXEC_PATH.
- Hermes runtime flags like HERMES_HOME, HERMES_PROFILE, HERMES_CONFIG, and HERMES_ENV are specifically blocked from the env writer.
- Legitimate integration credentials prefixed with HERMES_ (e.g., HERMES_SPOTIFY_CLIENT_ID) are explicitly allowed.
- The function _reject_denylisted_env_var ensures consistent validation across regular and secure environment writers.

## Concepts
- environment variable denylist
- RCE prevention
- runtime configuration
- security gate

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 7 · Confidence: 1_
