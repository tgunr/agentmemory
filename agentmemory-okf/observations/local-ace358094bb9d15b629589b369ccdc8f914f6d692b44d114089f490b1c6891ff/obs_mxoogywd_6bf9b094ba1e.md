---
type: CommandRun
title: Inspect Cargo.toml and macOS bundle script
description: Analyzing workspace configuration and build pipeline
resource: agentmemory://observation/obs_mxoogywd_6bf9b094ba1e
tags: ["Cargo workspace", "LTO (Link Time Optimization)", "macOS bundling", "CI/CD release channels", "codesigning", "commandrun"]
timestamp: 2026-12-15T12:28:37.933681+00:00
source: agentmemory
session_id: local-ace358094bb9d15b629589b369ccdc8f914f6d692b44d114089f490b1c6891ff
importance: 5
confidence: 1
---
# Summary

The user executed a complex command to inspect the workspace metadata, Cargo profiles, and the macOS bundling script logic. This was done to understand how release channels, artifacts (app/cli/tui), and build profiles are mapped during the macOS build process.

## Facts
- Cargo.toml defines a `[workspace.package]` with AGPL-3.0-only license.
- A custom profile `[profile.release-lto]` exists, inheriting from `release` with `lto = "thin"`.
- A shorthand `[profile.rlto]` is used to avoid Windows path length issues.
- The `script/macos/bundle` script handles multiple release channels: local, dev, preview, stable, and oss.
- The bundle script supports an `--artifact` flag with values: 'app', 'cli', 'warpctrl', or 'tui'.
- The bundle script uses environment variables for codesigning passwords via `--read-passwords-from-env`.

## Concepts
- Cargo workspace
- LTO (Link Time Optimization)
- macOS bundling
- CI/CD release channels
- codesigning

## Files
- `Cargo.toml`
- `script/macos/bundle`

_Importance: 5 · Confidence: 1_
