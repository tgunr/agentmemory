---
type: Search
title: Search for application_name() usages across Rust codebase
description: git grep across HEAD for application_name() in *.rs files
resource: agentmemory://observation/obs_mudw0jpk_e8abad9a5c7d
tags: ["application_name", "ChannelState::app_id", "Windows registry integration", "search"]
timestamp: 2026-09-23T09:15:13.732542+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

Located all call sites of application_name() in the Rust codebase, spanning persisted workspace, Windows registry/login item integration, settings init, code review diff state, and warp_core paths. This helps trace how the application name flows into OS-level integration and path derivation.

## Facts
- app/src/ai/persisted_workspace.rs:1091 uses ChannelState::app_id().application_name().to_string()
- app/src/app_id_tests.rs:9 asserts app_id.application_name() == "App"
- app/src/app_services/windows/registry.rs:30 sets registry string value to ChannelState::app_id().application_name()
- app/src/code_review/diff_state/local.rs:585 assigns app_name = app_id.application_name()
- app/src/login_item/windows.rs:90 uses ChannelState::app_id().application_name().to_owned()
- app/src/settings/init.rs:300 passes app_id.application_name() to RegistryBackedPreferences::new
- crates/warp_core/src/app_id_tests.rs:9 asserts app_id.application_name() == "App"
- crates/warp_core/src/paths.rs:373 matches on app_id.application_name() to derive base_app_name

## Concepts
- application_name
- ChannelState::app_id
- Windows registry integration

## Files
- `app/src/ai/persisted_workspace.rs`
- `app/src/app_id_tests.rs`
- `app/src/app_services/windows/registry.rs`
- `app/src/code_review/diff_state/local.rs`
- `app/src/login_item/windows.rs`
- `app/src/settings/init.rs`
- `crates/warp_core/src/app_id_tests.rs`
- `crates/warp_core/src/paths.rs`

_Importance: 4 · Confidence: 1_
