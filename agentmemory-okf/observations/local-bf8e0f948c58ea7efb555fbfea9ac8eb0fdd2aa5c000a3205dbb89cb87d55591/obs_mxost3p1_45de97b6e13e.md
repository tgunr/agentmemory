---
type: CommandRun
title: Search for PersonalDrive usage and env overrides
description: Investigating personal drive availability and configuration in Rust source
resource: agentmemory://observation/obs_mxost3p1_45de97b6e13e
tags: ["Rust", "PersonalDrive", "environment variable override", "UserWorkspaces", "commandrun"]
timestamp: 2026-12-15T14:30:02.485011+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 4
confidence: 1
---
# Summary

The user executed a complex grep command to locate references to 'personal_drive' across the codebase while filtering out tests. This was done to understand how the personal drive is accessed and if there are environment variable overrides for its configuration.

## Facts
- grep found multiple occurrences of "personal_drive" in app/src/settings/cloud_preferences_syncer.rs and app/src/tui_onboarding_markers.rs
- cloud_preferences_syncer.rs logs a warning when personal drive is unset
- UserWorkspaces::as_ref(ctx).personal_drive(ctx) is the pattern used to access the drive
- app/src/workspace/action.rs contains ImportToPersonalDrive action
- The "env override" grep returned no results for specific environment variable patterns in cloud_preferences_syncer.rs

## Concepts
- Rust
- PersonalDrive
- environment variable override
- UserWorkspaces

## Files
- `app/src/settings/cloud_preferences_syncer.rs`
- `app/src/cloud_object/mod.rs`
- `app/src/tui_onboarding_markers.rs`
- `app/src/workspace/action.rs`
- `app/src/workspace/mod.rs`

_Importance: 4 · Confidence: 1_
