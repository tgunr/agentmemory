---
type: CommandRun
title: Inspect app/Cargo.toml bundle and gui features
description: Checking package metadata and feature flags in the OpenWarp application
resource: agentmemory://observation/obs_mxoqi3jc_63a4ab100448
tags: ["Cargo.toml", "Rust features", "package metadata", "bundle configuration", "commandrun"]
timestamp: 2026-12-15T13:25:29.832265+00:00
source: agentmemory
session_id: local-3792dd23d4773196901026ae79abb3ef416041ad6e2f83dc71e31d196dbaf395
importance: 3
confidence: 1
---
# Summary

The user executed a grep command to inspect the Cargo.toml file for bundle metadata and GUI-related feature flags. This was done to understand how the application is bundled and what dependencies are activated when the GUI feature is enabled.

## Facts
- The command attempted to extract [package.metadata.bundle] configuration and 'gui' feature definitions from app/Cargo.toml.
- The bundle configuration section returned no content in the provided output snippet.
- The 'gui' feature is defined on line 753 and includes the 'voice_input' dependency: gui = ["voice_input"].

## Concepts
- Cargo.toml
- Rust features
- package metadata
- bundle configuration

## Files
- `app/Cargo.toml`

_Importance: 3 · Confidence: 1_
