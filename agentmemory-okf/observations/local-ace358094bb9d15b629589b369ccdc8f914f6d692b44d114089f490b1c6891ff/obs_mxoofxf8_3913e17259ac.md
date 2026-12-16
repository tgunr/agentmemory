---
type: CommandRun
title: Search build and run instructions
description: Grep AGENTS.md and CONTRIBUTING.md for development commands
resource: agentmemory://observation/obs_mxoofxf8_3913e17259ac
tags: ["cargo build", "rust development workflow", "presubmit scripts", "agent skills installation", "commandrun"]
timestamp: 2026-12-15T12:27:49.364113+00:00
source: agentmemory
session_id: local-ace358094bb9d15b629589b369ccdc8f914f6d692b44d114089f490b1c6891ff
importance: 4
confidence: 1
---
# Summary

The agent searched the repository's documentation to identify the standard build, run, test, and bootstrap commands. This information is critical for setting up the development environment and verifying changes.

## Facts
- Build/run GUI: `cargo run` / `./script/run`
- Build/run TUI: `./script/run-tui` (crates/warp_tui)
- Bundle GUI: `cargo bundle --bin warp`
- Test suite: `cargo nextest run --no-fail-fast --workspace`
- Presubmit: `./script/presubmit`
- Bootstrap/Setup: `./script/bootstrap` (includes agent skill installation)
- Formatting: `./script/run-clang-format.py` for C/C++/Obj-C

## Concepts
- cargo build
- rust development workflow
- presubmit scripts
- agent skills installation

## Files
- `AGENTS.md`
- `CONTRIBUTING.md`

_Importance: 4 · Confidence: 1_
