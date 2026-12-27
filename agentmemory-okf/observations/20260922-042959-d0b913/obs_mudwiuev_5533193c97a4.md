---
type: CommandRun
title: Searched for env var references in build scripts
description: grep for WARP_APP_NAME, GIT_RELEASE_TAG, ASSET_TARGET_DIR in app/build.rs and crates/warp_core/build.rs
resource: agentmemory://observation/obs_mudwiuev_5533193c97a4
tags: ["Cargo build script env vars", "rerun-if-env-changed", "build.rs", "commandrun"]
timestamp: 2026-09-23T09:29:27.414008+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

Ran a grep command to locate references to build-time environment variables WARP_APP_NAME, GIT_RELEASE_TAG, and ASSET_TARGET_DIR. The variables are used in app/build.rs as Cargo rerun-if-env-changed directives and env::var reads, with GIT_RELEASE_TAG defaulting to "v0" and WARP_APP_NAME defaulting to "Warp". The crates/warp_core/build.rs file contains no references to these variables.

## Facts
- app/build.rs line 120: cargo:rerun-if-env-changed=GIT_RELEASE_TAG
- app/build.rs line 121: cargo:rerun-if-env-changed=WARP_APP_NAME
- app/build.rs line 376: cargo:rerun-if-env-changed=ASSET_TARGET_DIR
- app/build.rs line 377: reads ASSET_TARGET_DIR via env::var
- app/build.rs line 471: reads GIT_RELEASE_TAG, defaults to "v0"
- app/build.rs line 472: reads WARP_APP_NAME, defaults to "Warp"
- No matches found in crates/warp_core/build.rs for the searched variables

## Concepts
- Cargo build script env vars
- rerun-if-env-changed
- build.rs

## Files
- `app/build.rs`
- `crates/warp_core/build.rs`

_Importance: 5 · Confidence: 1_
