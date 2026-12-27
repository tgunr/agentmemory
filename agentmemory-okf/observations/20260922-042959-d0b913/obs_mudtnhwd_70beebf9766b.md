---
type: discovery
title: Investigation of command-signatures dependency and stray directory
description: OpenWarp workspace Cargo.toml and crates/command-signatures-v2
resource: agentmemory://observation/obs_mudtnhwd_70beebf9766b
tags: ["Rust workspace dependencies", "Cargo.toml git dependencies", "stray untracked files", "discovery"]
timestamp: 2026-09-23T08:09:05.628556+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

The agent investigated the command-signatures setup in the OpenWarp workspace. It found that Cargo.toml references an external git dependency at a specific revision, while a local untracked directory crates/command-signatures-v2 contains stray JavaScript build artifacts that are neither tracked in git nor present in upstream/master.

## Facts
- Cargo.toml line 395 declares warp-command-signatures as a git dependency from https://github.com/warpdotdev/command-signatures.git at rev 48fd7aa5b7b4d99f5db57d1c5a25c47c05567fcf
- A local stray directory crates/command-signatures-v2 exists containing JS build artifacts including build/main.js and .yarn files
- git ls-files returns no entries for crates/command-signatures-v2, meaning it is not tracked in git
- git ls-tree upstream/master returns no matches for crates/command-signatures-v2, meaning it is not in the upstream branch

## Concepts
- Rust workspace dependencies
- Cargo.toml git dependencies
- stray untracked files

## Files
- `Cargo.toml`
- `crates/command-signatures-v2`

_Importance: 4 · Confidence: 1_
