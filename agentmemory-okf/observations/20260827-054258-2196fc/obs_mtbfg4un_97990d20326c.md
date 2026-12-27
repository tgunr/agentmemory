---
type: CommandRun
title: Secret leak detected in git diff for config.yaml
description: Ran leak scan in /Users/davec/.hermes; found cfat_dn2A9 in diff
resource: agentmemory://observation/obs_mtbfg4un_97990d20326c
tags: ["git diff secret scanning", "config.yaml", "environment variable substitution", "secret leak detection", "commandrun"]
timestamp: 2026-08-27T11:16:12.812214+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 7
confidence: 1
---
# Summary

A terminal command scanned git diff for literal secret strings in config.yaml and profiles/*/config.yaml. It detected the keyword "cfat_dn2A9" in the diff, indicating a potential secret leak in the version-controlled diff. The sample diff shows secret values being converted from spaced variable syntax to compact variable syntax, and git status confirms config.yaml is tracked and modified while .env is not listed.

## Facts
- Leak keyword "cfat_dn2A9" found in git diff output for config.yaml
- config.yaml is tracked and modified (git status: " M config.yaml")
- Diff shows AGENTMEMORY_SECRET and BRAVE_API_KEY reformatted from "${ VAR }" to "${VAR}"
- Authorization header changed from literal Bearer token to variable reference "${CLOU...ION}"
- profiles/ai/config.yaml and .env not shown as modified in git status
- Scan checked config.yaml and profiles/*/config.yaml against a list of secret keywords

## Concepts
- git diff secret scanning
- config.yaml
- environment variable substitution
- secret leak detection

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 7 · Confidence: 1_
