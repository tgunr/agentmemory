---
type: CommandRun
title: Listed project root directory contents
description: pwd and ls -la executed in /Users/davec/Work/openwarp
resource: agentmemory://observation/obs_mt1hhfb1_8fb81752347d
tags: ["Rust workspace", "Cargo", "monorepo directory layout", "agent configuration files", "spec-driven development", "commandrun"]
timestamp: 2026-08-20T12:15:30.488808+00:00
source: agentmemory
session_id: 20260820_065954_7c4c55
importance: 2
confidence: 1
---
# Summary

The command established the project root as /Users/davec/Work/openwarp and revealed a large Rust monorepo-style workspace with dedicated crates, specs, and agent configuration directories. This provides context for subsequent code exploration or edits within the repository.

## Facts
- Working directory is /Users/davec/Work/openwarp on macOS (user davec, staff group).
- Project root contains Cargo.toml (21444 bytes) and Cargo.lock (422199 bytes), indicating a Rust workspace.
- Top-level directories include app, crates (80 entries), specs (286 entries), script (43 entries), resources, docker, .agents, .claude, .warp, .github, and .vscode.
- Key root files: AGENTS.md (18096 bytes), README.md, CONTRIBUTING.md, FAQ.md, IDEA.md (created/modified 06:59), rust-toolchain.toml, flake.nix, deny.toml, diesel.toml.
- Hidden config present: .cargo, .config, .mcp.json, .gitattributes, .gitignore, .clippy.toml, .rustfmt.toml, .PSScriptAnalyzerSettings.psd1.
- Command exited with code 0 and no errors.

## Concepts
- Rust workspace
- Cargo
- monorepo directory layout
- agent configuration files
- spec-driven development

## Files
- `/Users/davec/Work/openwarp`
- `/Users/davec/Work/openwarp/Cargo.toml`
- `/Users/davec/Work/openwarp/Cargo.lock`
- `/Users/davec/Work/openwarp/AGENTS.md`
- `/Users/davec/Work/openwarp/IDEA.md`
- `/Users/davec/Work/openwarp/crates`
- `/Users/davec/Work/openwarp/specs`
- `/Users/davec/Work/openwarp/script`

_Importance: 2 · Confidence: 1_
