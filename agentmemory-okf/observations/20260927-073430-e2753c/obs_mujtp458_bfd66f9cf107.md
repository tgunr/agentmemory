---
type: CommandRun
title: Inspected @kilocode/cli package structure and version
description: Terminal command listing bin/node_modules and reading package.json
resource: agentmemory://observation/obs_mujtp458_bfd66f9cf107
tags: ["Node.js CLI package inspection", "package.json metadata extraction", "kilocode CLI", "commandrun"]
timestamp: 2026-09-27T12:56:58.169243+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the @kilocode/cli Node.js package by listing its executable binaries and node_modules, then extracted the version and dependencies from package.json using python3. The package is version 7.5.14 with no declared dependencies, and its bin directory exposes four entry points including the main kilo CLI and a sandbox mutation worker. The operation was approved by the user after a HIGH security warning about piping cat output directly to an interpreter.

## Facts
- Package located at /Users/davec/.local/lib/node_modules/@kilocode/cli
- bin/ directory contains: console, kilo, kilo-sandbox-mutation-worker.js, tree-sitter
- node_modules/ directory contains: @kilocode
- Package version is 7.5.14
- dependencies field in package.json is empty ({})
- Command required user approval due to security scan flagging pipe-to-interpreter pattern (cat | python3)

## Concepts
- Node.js CLI package inspection
- package.json metadata extraction
- kilocode CLI

## Files
- `/Users/davec/.local/lib/node_modules/@kilocode/cli/package.json`
- `/Users/davec/.local/lib/node_modules/@kilocode/cli/bin/`

_Importance: 3 · Confidence: 1_
