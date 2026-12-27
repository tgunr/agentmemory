---
type: FileRead
title: Read Freefall Makefile build targets and monorepo config
description: Tool read_file on Makefile at offset 46, limit 80
resource: agentmemory://observation/obs_mxxj9kbl_c796450d283b
tags: ["Makefile build system", "Rust toolchain pinning", "monorepo", "Python virtualenv", "cross-platform builds", "fileread"]
timestamp: 2026-12-21T17:12:49.953639+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

The agent read lines 46 onward of the Freefall project Makefile, revealing build targets for Python/Swift testing, macOS app and DMG building, and a monorepo section with pinned Rust toolchain 1.98.1 and cross-compile targets for Windows and Linux. The venv target creates a Python virtual environment exclusively for tests, and test-gate-parity validates Rust gate parity against the Python gate. This read provides essential context for the project's build system and multi-language test infrastructure.

## Facts
- File path: /Users/davec/Work/freefall/Makefile
- Read offset 46, limit 80; total_lines 309, file_size 14359, truncated true
- Build targets include brain-only, open, brain, doctor, demo, dmg, dmg-check, test, test-python, test-swift, clean
- Monorepo section defines CLIENTS := clients/Cargo.toml
- Pinned RUST_TOOLCHAIN := 1.98.1
- Windows target x86_64-pc-windows-msvc; Linux target x86_64-unknown-linux-gnu
- venv target builds .venv for tests only, never writes installed app's brain path
- test-gate-parity compares Rust brain safety gate against Python gate verdicts

## Concepts
- Makefile build system
- Rust toolchain pinning
- monorepo
- Python virtualenv
- cross-platform builds

## Files
- `/Users/davec/Work/freefall/Makefile`

_Importance: 5 · Confidence: 1_
