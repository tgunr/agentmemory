---
type: discovery
title: Investigate HERMES_PYTHON build helper pattern
description: Analyzing Python execution logic and documentation references
resource: agentmemory://observation/obs_mwjcjv2x_08eaaf0f297c
tags: ["hermetic build environment", "environment variable injection", "Python interpreter pinning", "HERMES_PYTHON", "dmgbuild setup", "discovery"]
timestamp: 2026-11-16T14:16:24.293527+00:00
source: agentmemory
session_id: local-d8990a682912bc769e4607cb9d9345167e788d3b6f7b6fe407e0640a823d637a
importance: 6
confidence: 1
---
# Summary

I inspected the build scripts and documentation to understand how Python is managed during the build process. The system relies on the `HERMES_PYTHON` environment variable to ensure build reproducibility by avoiding ambient Python environments.

## Facts
- The build system uses a specific environment variable `HERMES_PYTHON` to point to a prepared Python interpreter.
- `scripts/build/python.mjs` provides a `runPython` utility that enforces the use of this variable instead of ambient environments.
- `apps/desktop/scripts/prepare-dmgbuild.mjs` uses `runPython` to execute a Python script that sets up the dmgbuild environment.
- Documentation across multiple languages (English, Simplified Chinese) confirms `HERMES_PYTHON` is the standard way to pin the interpreter.

## Concepts
- hermetic build environment
- environment variable injection
- Python interpreter pinning
- HERMES_PYTHON
- dmgbuild setup

## Files
- `scripts/build/python.mjs`
- `apps/desktop/scripts/prepare-dmgbuild.mjs`

_Importance: 6 · Confidence: 1_
