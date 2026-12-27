---
type: CommandRun
title: Inspect WARP_APP_NAME usage in app/build.rs
description: Found two references to the app name environment variable
resource: agentmemory://observation/obs_mudwj3eh_640a1795e2a5
tags: ["Rust build script", "environment variable", "app naming", "commandrun"]
timestamp: 2026-09-23T09:29:39.063024+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

The build script responds to changes in WARP_APP_NAME and uses it to determine the application name, falling back to "Warp" when unset. This confirms the environment variable is wired into build-time app naming.

## Facts
- grep -c found 2 occurrences of WARP_APP_NAME in app/build.rs
- Line 121 declares cargo:rerun-if-env-changed=WARP_APP_NAME
- Line 472 sets app_name from env::var("WARP_APP_NAME"), defaulting to "Warp"

## Concepts
- Rust build script
- environment variable
- app naming

## Files
- `app/build.rs`

_Importance: 4 · Confidence: 1_
