---
type: discovery
title: OpenWarp OSS Launch and Diagnostic Summary
description: Verification of GUI stability and CLI smoke tests
resource: agentmemory://observation/obs_mxosv0a4_8cb18ccc955a
tags: ["ad-hoc signing", "macOS keychain ACL", "CLI smoke testing", "SQLite WAL recovery", "shell bootstrapping", "discovery"]
timestamp: 2026-12-15T14:31:31.372584+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 5
confidence: 1
---
# Summary

The OpenWarp OSS build was successfully launched and verified. The GUI is stable, the shell is bootstrapped, and the primary startup blocker (macOS keychain prompt) was resolved via user approval, though it will recur until a stable identity is used for signing.

## Facts
- WarpOss.app launched successfully and has been running for ~11 minutes.
- Startup was previously blocked by macOS keychain ACL prompt due to ad-hoc signing (cdhash changes per rebuild).
- CLI smoke tests (--help, --version, completions) passed; auth-related commands correctly report "not logged in".
- `no such table: welcome_panes` errors are in the installed OpenWarp.app logs, not this OSS build.
- SQLite error 283 (WAL recovered) and TOML parse error in ~/.codex/config.toml noted.

## Concepts
- ad-hoc signing
- macOS keychain ACL
- CLI smoke testing
- SQLite WAL recovery
- shell bootstrapping

## Files
- `/Users/davec/Work/OpenWarp/target/debug/bundle/osx/WarpOss.app`
- `~/.codex/config.toml`
- `~/Library/Logs/warp-oss.log`

_Importance: 5 · Confidence: 1_
