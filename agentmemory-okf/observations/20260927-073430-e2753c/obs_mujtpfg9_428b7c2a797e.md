---
type: discovery
title: Kilo CLI binary directory contents inspected
description: Listed and identified files in kilocode CLI bin directory
resource: agentmemory://observation/obs_mujtpfg9_428b7c2a797e
tags: ["CLI binary inspection", "Mach-O executable", "node_modules directory structure", "discovery"]
timestamp: 2026-09-27T12:57:12.821046+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 3
confidence: 1
---
# Summary

Inspected the kilocode CLI native binary directory to understand its contents. Confirmed the presence of the main arm64 Mach-O executable (~135MB), a sandbox mutation worker script, and supporting directories.

## Facts
- Directory: ~/.local/lib/node_modules/@kilocode/cli/node_modules/@kilocode/cli-darwin-arm64/bin
- Contains kilo: Mach-O 64-bit executable arm64, 135058658 bytes
- Contains kilo-sandbox-mutation-worker.js: Java source, ASCII text, 3499 bytes
- Contains console and tree-sitter directories
- Command exit code: 0

## Concepts
- CLI binary inspection
- Mach-O executable
- node_modules directory structure

## Files
- `~/.local/lib/node_modules/@kilocode/cli/node_modules/@kilocode/cli-darwin-arm64/bin/kilo`
- `~/.local/lib/node_modules/@kilocode/cli/node_modules/@kilocode/cli-darwin-arm64/bin/kilo-sandbox-mutation-worker.js`
- `~/.local/lib/node_modules/@kilocode/cli/node_modules/@kilocode/cli-darwin-arm64/bin/console`
- `~/.local/lib/node_modules/@kilocode/cli/node_modules/@kilocode/cli-darwin-arm64/bin/tree-sitter`

_Importance: 3 · Confidence: 1_
