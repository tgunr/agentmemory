---
type: Search
title: Locate profile delete and purge-identity references in hermes_cli
description: Search for delete command and purge-identity usage across profile modules
resource: agentmemory://observation/obs_mupx9h3i_08fdfdcbcf1e
tags: ["profile delete", "purge-identity", "hermes CLI", "search"]
timestamp: 2026-10-01T19:23:23.980084+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 2
confidence: 1
---
# Summary

A grep search located the profile deletion entry point in profile_cmd.py and identified four files referencing purge-identity. This helps navigate the profile deletion code path for further inspection.

## Facts
- hermes_cli/profile_cmd.py defines `_profile_delete` at line 290
- String "purge-identity" appears in hermes_cli/subcommands/profile.py, hermes_cli/profile_cmd.py, hermes_cli/profile_identity.py, hermes_cli/profiles.py
- No matches found in hermes_cli/profiles_cmd.py for the delete pattern

## Concepts
- profile delete
- purge-identity
- hermes CLI

## Files
- `hermes_cli/profile_cmd.py`
- `hermes_cli/subcommands/profile.py`
- `hermes_cli/profile_identity.py`
- `hermes_cli/profiles.py`

_Importance: 2 · Confidence: 1_
