---
type: file_edit
title: Patch client-key-wiring.md shell snippet in api-access skill
description: Fix invalid `_k =` assignment and add quote stripping plus .zshenv guidance
resource: agentmemory://observation/obs_mwa4bvmz_275bf316f4ea
tags: ["dotenv parsing", "zshenv non-interactive shells", "shell quoting", "file_edit"]
timestamp: 2026-11-10T03:16:19.296168+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 4
confidence: 1
---
# Summary

A patch corrected the shell assignment syntax in the client key wiring reference and added quote stripping for values read from ~/.hermes/.env. It also documented that .zshenv runs in non-interactive shells, so the snippet should stay cheap and avoid sourcing the entire dotenv file.

## Facts
- Patched references/client-key-wiring.md in skill api-access via skill_manage
- Old snippet used `_k ="$(...)"` (invalid spacing) and noted real syntax separately
- New snippet uses `_k="$(...)"` and strips surrounding single/double quotes via sed
- Added note that .zshenv is sourced by non-interactive shells, so keep it to cheap sed/grep and do not source the whole dotenv file

## Concepts
- dotenv parsing
- zshenv non-interactive shells
- shell quoting

## Files
- `references/client-key-wiring.md`

_Importance: 4 · Confidence: 1_
