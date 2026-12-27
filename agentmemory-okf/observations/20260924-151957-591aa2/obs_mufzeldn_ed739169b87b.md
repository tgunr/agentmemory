---
type: CommandRun
title: Listed hermes-agent repository root contents
description: Inspected /Users/davec/.hermes/hermes-agent directory
resource: agentmemory://observation/obs_mufzeldn_ed739169b87b
tags: ["repository structure", "project layout", "commandrun"]
timestamp: 2026-09-24T20:25:40.277597+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 1
confidence: 1
---
# Summary

Executed ls -la on the hermes-agent repository root to inspect its structure. The directory is a git project containing Python runtime artifacts, environment configuration examples, Docker ignore rules, and CI-related directories.

## Facts
- Directory is a git repository (.git present) with 134 entries
- Contains project config files: .env.example, .dockerignore, .coderabbit.yaml, .gitignore, .hadolint.yaml, .mailmap, .npmrc, .nvmrc
- Runtime artifacts present: __pycache__, .bytecode-fingerprint, .hermes-runtime, .hermes-bootstrap-complete
- CI/automation config under .github and .kilo directories

## Concepts
- repository structure
- project layout

## Files
- `/Users/davec/.hermes/hermes-agent/`

_Importance: 1 · Confidence: 1_
