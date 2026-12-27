---
type: CommandRun
title: Search for OpenWarp references in tracked Rust files
description: Ran git grep in /Users/davec/Work/openwarp repository HEAD
resource: agentmemory://observation/obs_muduypvf_9d2fc31c6b4d
tags: ["git grep", "Rust source code search", "OpenWarp project references", "commandrun"]
timestamp: 2026-09-23T08:45:48.793685+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

The agent ran a git grep over the OpenWarp repository's tracked Rust files at HEAD to find all source files referencing "OpenWarp". The search returned 8 files spanning AI, auth, cloud object, drive, features, and integration testing modules, giving a map of where the project name appears in the codebase.

## Facts
- Command searched tracked *.rs files at HEAD for the string "OpenWarp"
- Found 8 files containing "OpenWarp": app/src/ai/agent_tips.rs, app/src/app_state.rs, app/src/auth/auth_view_shared_helpers.rs, app/src/cloud_object/mod.rs, app/src/drive/mod.rs, app/src/features.rs, app/src/integration_testing/notebook/step.rs, app/src/integration_testing/workflow/step.rs
- Command exit code was 0 (success)
- Project working directory: /Users/davec/Work/openwarp

## Concepts
- git grep
- Rust source code search
- OpenWarp project references

## Files
- `app/src/ai/agent_tips.rs`
- `app/src/app_state.rs`
- `app/src/auth/auth_view_shared_helpers.rs`
- `app/src/cloud_object/mod.rs`
- `app/src/drive/mod.rs`
- `app/src/features.rs`
- `app/src/integration_testing/notebook/step.rs`
- `app/src/integration_testing/workflow/step.rs`

_Importance: 3 · Confidence: 1_
