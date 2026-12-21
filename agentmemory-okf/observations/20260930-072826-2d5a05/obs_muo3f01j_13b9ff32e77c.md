---
type: CommandRun
title: Inspected Hermes Agent repo root and package metadata
description: Command exited 0 and listed lockfiles/workspace config in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_muo3f01j_13b9ff32e77c
tags: ["Hermes Agent", "npm workspaces", "monorepo", "lockfiles", "commandrun"]
timestamp: 2026-09-30T12:40:07.157197+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 2
confidence: 1
---
# Summary

The command inspected the Hermes Agent checkout to understand its dependency layout and workspace setup. It confirmed a monorepo with npm workspaces and multiple lockfiles, which is relevant for subsequent installation or dependency diagnostics.

## Facts
- Ran in ~/.hermes/hermes-agent and exited with code 0.
- Root contains flake.lock, uv.lock, package-lock.json, install-stamp.json, package.json, and test_durations.json; no apps/desktop lockfile entries were shown.
- node_modules contains scoped packages including @alcalzone, @antfu, and @asamuzakjp (first three listed).
- package.json defines hermes-agent v1.0.0 as a private AI agent with tool-calling and a flexible toolsets system.
- Workspaces are apps/*, ui-tui, ui-tui/packages/*, web, and tests-js.
- Scripts include install:root (npm install --workspaces=false), install:web, install:tui, and install:desktop, plus check/fix across workspaces and a postinstall message.
- Repository URL is git+https://github.com/NousResearch/Hermes-Agent.git.

## Concepts
- Hermes Agent
- npm workspaces
- monorepo
- lockfiles

## Files
- `~/.hermes/hermes-agent/package.json`
- `~/.hermes/hermes-agent/flake.lock`
- `~/.hermes/hermes-agent/uv.lock`
- `~/.hermes/hermes-agent/package-lock.json`
- `~/.hermes/hermes-agent/install-stamp.json`
- `~/.hermes/hermes-agent/test_durations.json`

_Importance: 2 · Confidence: 1_
