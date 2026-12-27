---
type: Search
title: Cargo.toml feature flags search in OpenWarp
description: Searched /Users/davec/Work/openwarp/app/Cargo.toml for features and metadata patterns
resource: agentmemory://observation/obs_mudvssua_e988c17a5ca0
tags: ["Cargo.toml", "feature flags", "Rust workspace", "feature gating", "OpenWarp", "search"]
timestamp: 2026-09-23T09:09:12.317891+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

A file search on the OpenWarp Cargo.toml located the [features] section starting at line 463, exposing feature gates for TUI, AI resume, agent mode, computer use, debugging, XML planning, and onboarding. The search also confirmed workspace-level ai and ai_types dependencies and the start of the default feature list at line 502.

## Facts
- Path searched: /Users/davec/Work/openwarp/app/Cargo.toml
- Pattern matched lines including authors, required-features, ai.workspace, ai_types.workspace, and the [features] section
- [features] section begins at line 463
- Feature flags include tui, ai_resume_button, agent_mode, agent_mode_computer_use, background_computer_use, agent_mode_debug, agent_mode_primary_xml, agent_mode_pre_plan_xml, agent_onboarding, ask_user_question, async_find, and others
- default feature block starts at line 502
- ai dependency declared at line 419 with workspace = true and features = ["test-util"]

## Concepts
- Cargo.toml
- feature flags
- Rust workspace
- feature gating
- OpenWarp

## Files
- `/Users/davec/Work/openwarp/app/Cargo.toml`

_Importance: 5 · Confidence: 1_
