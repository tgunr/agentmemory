---
type: file_write
title: Create amazon-access config.py with TOML loading and paths
description: User-owned configuration module for amazon-access, based on DESIGN.md section 10
resource: agentmemory://observation/obs_mxuepy3y_ef1e8e1956d7
tags: ["TOML configuration", "Python dataclasses", "frozen dataclass", "pathlib paths", "environment variable defaults", "dataclasses.replace", "tomllib and tomli fallback", "file_write"]
timestamp: 2026-12-19T12:42:17.710726+00:00
source: agentmemory
session_id: local-8e515e798b966dfb409efc00c88a1d094f575fbd671a2d00cdc3f55d0d059a1e
importance: 6
confidence: 1
---
# Summary

The agent wrote the user-owned configuration module for amazon-access, defining defaults and paths for verification TTL, request delay, page limits, headless mode, and audit logging. The loader reads TOML from an explicit path or the configured home and intentionally ignores unknown keys so sibling features can add settings. This establishes the configuration foundation for the project.

## Facts
- Wrote /home/davec/.hermes/kanban/workspaces/t_e9953b8d/amazon-access/src/amazon_access/config.py, 2404 bytes, with directories created and verification and lint reported ok.
- Defines a frozen dataclass Config with defaults region amazon.com, verify_ttl_hours 12, request_delay_seconds 2.0, max_pages_per_run 30, headless False, audit_enabled True, and a home Path.
- default_home uses the AMAZON_ACCESS_HOME environment variable or ~/.hermes/amazon-access and expands the user home directory.
- Config properties expose config_path as home/config.toml, audit_path as home/audit.jsonl, lock_path as home/run.lock, screenshots_root as home/screenshots, and base_url as https://www.{region}.
- with_region uses dataclasses.replace to set a new region when provided, otherwise returns the same Config.
- load_config accepts an optional config path or home and loads TOML using tomllib on Python 3.11 and later or tomli as a fallback, tolerates unknown keys, parses known keys into int float and bool values, and returns a Config.

## Concepts
- TOML configuration
- Python dataclasses
- frozen dataclass
- pathlib paths
- environment variable defaults
- dataclasses.replace
- tomllib and tomli fallback

## Files
- `/home/davec/.hermes/kanban/workspaces/t_e9953b8d/amazon-access/src/amazon_access/config.py`

_Importance: 6 · Confidence: 1_
