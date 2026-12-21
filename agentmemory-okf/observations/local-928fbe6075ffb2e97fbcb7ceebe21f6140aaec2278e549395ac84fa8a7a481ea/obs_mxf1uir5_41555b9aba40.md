---
type: Search
title: Vault pattern YAML search in .hermes directory
description: post_tool_call hook output
resource: agentmemory://observation/obs_mxf1uir5_41555b9aba40
tags: ["file search", "hidden files", "gitignore", "YAML plugin catalog", "search"]
timestamp: 2026-12-08T18:45:23.441364+00:00
source: agentmemory
session_id: local-928fbe6075ffb2e97fbcb7ceebe21f6140aaec2278e549395ac84fa8a7a481ea
importance: 2
confidence: 1
---
# Summary

A file search for the "vault" pattern across *.yaml files in /Users/davec/.hermes found no visible results because all 526 matches in 50 files reside in hidden or gitignored directories, such as plugin-catalog YAML files including vaultwarden.yaml and ciphervault.yaml.

## Facts
- Tool: search_files, duration 662ms, status ok
- Searched /Users/davec/.hermes for pattern "vault" in *.yaml files
- Result: 0 visible matches; 526 matches in 50 hidden or gitignored files
- Example matched files: secure-env-ingress.yaml, vaultwarden.yaml, ciphervault.yaml, constraint-vault.yaml
- Hidden/gitignored results are excluded by default

## Concepts
- file search
- hidden files
- gitignore
- YAML plugin catalog

## Files
- `/Users/davec/.hermes`

_Importance: 2 · Confidence: 1_
