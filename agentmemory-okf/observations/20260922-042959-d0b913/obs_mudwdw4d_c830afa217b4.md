---
type: Search
title: build.rs searched for env vars, panics, and framework override references
description: search_files on /Users/davec/Work/openwarp/app/build.rs matching env::var, panic!, expect, FRAMEWORK_OVERRIDE, WARP_APP_NAME, BUNDLE_ID, GIT
resource: agentmemory://observation/obs_mudwdw4d_c830afa217b4
tags: ["build.rs", "cargo build script", "environment variables", "panic error handling", "macOS dock tile plugin", "FRAMEWORK_OVERRIDE", "WARP_APP_NAME", "GIT_RELEASE_TAG", "search"]
timestamp: 2026-09-23T09:25:36.345116+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

A search of build.rs found 50 matches for environment variable access, panic!, expect(), and framework/GIT-related patterns. The build script heavily relies on Cargo environment variables for macOS dock tile plugin builds, config generation, and asset handling, with FRAMEWORK_OVERRIDE, WARP_APP_NAME, and GIT_RELEASE_TAG used as rerun-if-env-changed triggers. Many operations use expect() or panic! for error handling on missing environment variables or failed subprocess execution.

## Facts
- 50 total matches found; output truncated after showing build.rs matches
- build.rs lines 30-31 read CARGO_CFG_TARGET_OS and CARGO_CFG_TARGET_FAMILY via env::var
- Lines 53-54 expect MACOSX_DEPLOYMENT_TARGET to be set for macOS builds
- Lines 120-121 emit cargo:rerun-if-env-changed for GIT_RELEASE_TAG and WARP_APP_NAME
- Line 248 emits cargo:rerun-if-env-changed for FRAMEWORK_OVERRIDE
- Line 256 reads FRAMEWORK_OVERRIDE with fallback to "default"
- Lines 203, 208, 213 panic on config generator execution/write failures
- Line 371 panics: get_xcode_toolchain is only supported on macOS
- Line 422-423 reads CARGO_CFG_TARGET_ARCH via std::env::var with expect

## Concepts
- build.rs
- cargo build script
- environment variables
- panic error handling
- macOS dock tile plugin
- FRAMEWORK_OVERRIDE
- WARP_APP_NAME
- GIT_RELEASE_TAG

## Files
- `/Users/davec/Work/openwarp/app/build.rs`

_Importance: 4 · Confidence: 1_
