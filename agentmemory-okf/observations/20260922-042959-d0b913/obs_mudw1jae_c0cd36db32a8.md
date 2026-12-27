---
type: Search
title: Search for secure_storage::register usages in openwarp
description: git grep across *.rs files for registration call sites
resource: agentmemory://observation/obs_mudw1jae_c0cd36db32a8
tags: ["secure storage registration", "conditional backend selection", "search"]
timestamp: 2026-09-23T09:15:59.841625+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

A git grep found all call sites of secure_storage::register in the Rust codebase. Tests consistently use register_noop, while app/src/lib.rs contains the runtime selection logic choosing between unavailable, noop, fallback, and directory-backed implementations.

## Facts
- Test files use warpui_extras::secure_storage::register_noop for mock contexts: prompt_alert_tests.rs:89, geap_credentials_tests.rs:223, request_usage_model_tests.rs:94, auth_manager_tests.rs:287
- Production registration logic lives in app/src/lib.rs lines 1474-1483
- lib.rs conditionally calls register_unavailable, register_noop, register_with_fallback, or register_with_dir based on context
- register_with_fallback and register_with_dir both take warp_core::paths::state_dir() as the directory argument

## Concepts
- secure storage registration
- conditional backend selection

## Files
- `app/src/lib.rs`
- `app/src/ai/blocklist/prompt/prompt_alert_tests.rs`
- `app/src/ai/geap_credentials_tests.rs`
- `app/src/ai/request_usage_model_tests.rs`
- `app/src/auth/auth_manager_tests.rs`

_Importance: 4 · Confidence: 1_
