---
type: FileRead
title: Read root Cargo.toml workspace configuration
description: Inspected Rust workspace members and default-members for the Warp repository
resource: agentmemory://observation/obs_mt1hhh9e_1fb60909e848
tags: ["Rust workspace", "Cargo.toml", "default-members", "path dependencies", "AGPL-3.0 license", "wasm helper crate", "fileread"]
timestamp: 2026-08-20T12:15:33.023224+00:00
source: agentmemory
session_id: 20260820_065954_7c4c55
importance: 2
confidence: 1
---
# Summary

The agent read the root Cargo.toml to understand the repository's Rust workspace structure and which crates are built by default. This is useful for navigating the monorepo and knowing which crates are included in normal builds versus excluded helper/test-only crates.

## Facts
- Root Cargo.toml defines a workspace with members = ["crates/*", "app"] and resolver = "2".
- default-members includes app and crates/channel_versions, crates/command, crates/editor, crates/graphql, crates/markdown_parser, crates/sum_tree, crates/warpui, crates/warp_completer, crates/warp_terminal, crates/warp_util.
- serve-wasm is excluded from default members because it is a helper for serving wasm binaries and should not be regularly compiled or tested.
- integration crate is excluded from default members since it is used only for testing.
- [workspace.package] sets authors = ["Warp Team <dev@warp.dev>"], license = "AGPL-3.0-only", publish = false.
- [workspace.dependencies] defines local path dependencies for crates such as ai, app-installation-detection, asset_cache, asset_macro, build_cache, channel_versions (with default-features = false), command, command-signatures-v2, cloud_objects, cloud_object_client, cloud_object_persistence, cloud_object_models, computer_use, field_mask, firebase, fuzzy_match, handlebars, http_client, and http_server.

## Concepts
- Rust workspace
- Cargo.toml
- default-members
- path dependencies
- AGPL-3.0 license
- wasm helper crate

## Files
- `Cargo.toml`

_Importance: 2 · Confidence: 1_
