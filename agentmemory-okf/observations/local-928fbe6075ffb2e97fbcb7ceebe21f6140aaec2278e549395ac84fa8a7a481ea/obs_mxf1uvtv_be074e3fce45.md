---
type: Search
title: Searched ~/.hermes/config.yaml for browser and Bitwarden settings
description: search_files query matched three lines in config.yaml
resource: agentmemory://observation/obs_mxf1uvtv_be074e3fce45
tags: ["config file search", "YAML configuration", "browser profile settings", "Bitwarden integration", "search"]
timestamp: 2026-12-08T18:45:40.387508+00:00
source: agentmemory
session_id: local-928fbe6075ffb2e97fbcb7ceebe21f6140aaec2278e549395ac84fa8a7a481ea
importance: 2
confidence: 1
---
# Summary

A search of ~/.hermes/config.yaml was run to locate browser, profile, and Bitwarden configuration keys. All three matches were found in the same file, indicating these settings are grouped within the Hermes configuration rather than spread across other files.

## Facts
- Search pattern was "bitwarden|browser:|use_real_profile" restricted to file_glob config.yaml under /Users/davec/.hermes, limit 10.
- Line 122 of /Users/davec/.hermes/config.yaml contains "browser:".
- Line 141 contains "  use_real_profile: true" (nested setting enabled).
- Line 1131 contains "  bitwarden:" (a Bitwarden-related config section).
- Result returned total_count 3 with all matches in the same config file.

## Concepts
- config file search
- YAML configuration
- browser profile settings
- Bitwarden integration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
