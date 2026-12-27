---
type: discovery
title: Check KILO_API_KEY length and prefix via login shell
description: Key is 311 chars with JWT-style prefix eyJh; reloaded by login shell despite unset
resource: agentmemory://observation/obs_mwa4aeju_6fb628f963e2
tags: ["environment variables", "shell profile", "JWT", "KILO_API_KEY", "discovery"]
timestamp: 2026-11-10T03:15:10.469916+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

A probe unsetting KILO_API_KEY and invoking a login zsh to print its length and prefix revealed the key is 311 characters long and begins with a JWT-style base64 prefix (eyJh). Because the login shell re-sources profile configuration, the variable is restored even after being unset, indicating it is defined in shell startup files rather than only the current process environment.

## Facts
- Command ran `env -u KILO_API_KEY` then a login zsh to print the variable's length and first 4 chars
- Result: len=311, prefix=eyJh (base64/JWT-style prefix)
- Login shell re-sourced profile startup files, restoring KILO_API_KEY after it was unset
- Exit code 0 with no error

## Concepts
- environment variables
- shell profile
- JWT
- KILO_API_KEY

_Importance: 5 · Confidence: 1_
