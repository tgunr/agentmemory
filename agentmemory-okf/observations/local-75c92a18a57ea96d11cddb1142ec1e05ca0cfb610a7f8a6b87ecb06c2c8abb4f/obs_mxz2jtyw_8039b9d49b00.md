---
type: CommandRun
title: Inspect Hermes config loading and profile resolution
description: Read config_defaults head and searched config.py for config.yaml/profile functions
resource: agentmemory://observation/obs_mxz2jtyw_8039b9d49b00
tags: ["config loading", "profile resolution", "config.yaml", "commandrun"]
timestamp: 2026-12-22T19:00:27.896717+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 3
confidence: 1
---
# Summary

The inspection confirmed where Hermes configuration is loaded and showed that profile handling is represented through environment constants rather than a dedicated get_profile_config function. It also surfaced the config.yaml-centric structure of config.py, including validation and migration paths.

## Facts
- Command ran from ~/.hermes and inspected hermes-agent/hermes_cli/config_defaults.py plus hermes-agent/hermes_cli/config.py.
- config.py contains numerous config.yaml references, including config validation and migration-related code.
- load_config is defined at line 1777 and load_config_readonly at line 1782.
- Profile-related environment constants are referenced around line 132; no get_profile_config function was found.
- Command exited successfully with no error.

## Concepts
- config loading
- profile resolution
- config.yaml

## Files
- `hermes-agent/hermes_cli/config_defaults.py`
- `hermes-agent/hermes_cli/config.py`

_Importance: 3 · Confidence: 1_
