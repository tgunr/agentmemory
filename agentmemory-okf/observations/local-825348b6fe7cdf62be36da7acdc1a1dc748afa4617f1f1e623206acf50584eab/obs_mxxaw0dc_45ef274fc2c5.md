---
type: CommandRun
title: Searched for app-provider references in Freefall Swift sources
description: Terminal grep in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxxaw0dc_45ef274fc2c5
tags: ["CLI argument handling", "Swift", "app-provider flag", "commandrun"]
timestamp: 2026-12-21T13:18:20.640268+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

A terminal search located references to the `--app-provider` CLI flag in the Freefall project. The flag appears in BrainLaunch.swift both as documentation and as an argument passed to the serve subcommand, indicating it wires a user-configured model provider into the CLI serve flow.

## Facts
- Command: grep -rln "app-provider" app/Sources | head; grep -rn "app-provider" app/Sources --include=*.swift | head -10
- Found in app/Sources/FreefallCore/BrainLaunch.swift
- Line 411: comment documenting `--app-provider`: a model the user's config file names for the same
- Line 416: `--app-provider` flag passed to `freefall.cli serve` with variable providerSpec
- Exit code 0, duration 162ms, no error

## Concepts
- CLI argument handling
- Swift
- app-provider flag

## Files
- `app/Sources/FreefallCore/BrainLaunch.swift`

_Importance: 3 · Confidence: 1_
