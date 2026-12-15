---
type: CommandRun
title: Project inspection and build artifact audit
description: Checking directory sizes, installation status, and Tauri configuration
resource: agentmemory://observation/obs_mxohatne_d6b680e5578f
tags: ["Tauri configuration", "Rust build artifacts", "disk usage analysis", "commandrun"]
timestamp: 2026-12-15T09:07:53.882356+00:00
source: agentmemory
session_id: local-53ba8f631e7993a6608042dbaaf54b81784c0ef897ae9637ba3f66aabf20116f
importance: 3
confidence: 1
---
# Summary

The user ran a diagnostic command to assess the project's disk usage, verify the Tauri configuration, and check for existing installations. This provides a baseline of the project's current state and build artifacts.

## Facts
- src-tauri/target directory is 3.6G
- Product name is "AI Prompt Vault" with identifier "com.aipromptvault.app"
- Release binary exists at src-tauri/target/release/ai-prompt-vault (12M)
- The app is not installed in standard /Applications directories
- Recent file modification date for core files is 2026-03-15

## Concepts
- Tauri configuration
- Rust build artifacts
- disk usage analysis

## Files
- `src-tauri/target`
- `src-tauri/src`
- `src-tauri/Cargo.toml`
- `src-tauri/tauri.conf.json`
- `src-tauri/target/release/ai-prompt-vault`
- `src/App.tsx`
- `SPEC.md`

_Importance: 3 · Confidence: 1_
