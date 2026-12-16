---
type: discovery
title: Inspect Desktop Build and Installation State
description: Verifying build hashes, git commit, and installation metadata
resource: agentmemory://observation/obs_mv2pk7is_3500b5631e1d
tags: ["build provenance", "build artifacts", "installation metadata", "git rev-parse", "discovery"]
timestamp: 2026-10-10T18:08:48.145605+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 4
confidence: 1
---
# Summary

The user inspected the build artifacts and installation status of the Hermes desktop application. This confirms the consistency between the local git repository (f86276d2eb) and the compiled build stamp, ensuring the current environment matches the expected build version.

## Facts
- Platform: darwin/arm64, Node: 26.7.0
- Current Git HEAD: f86276d2eb
- Build timestamp: 2026-10-10T17:13:00.127Z
- Output hash: 198b09e5f8551efd2d7d0048765c5ffc1fb7ed9f0b7cb1ece7763264dcb22925
- Installation ID: d6135c3c-7ddd-49aa-a965-cfed082b17a2

## Concepts
- build provenance
- build artifacts
- installation metadata
- git rev-parse

## Files
- `~/.hermes/hermes-agent/apps/desktop/dist/hermes-build.json`
- `~/.hermes/hermes-agent/apps/desktop/build/install-stamp.json`
- `~/Library/Application Support/Hermes/desktop-installation.json`

_Importance: 4 · Confidence: 1_
