---
type: FileRead
title: Read Hermes CLI configuration utility functions
description: Examining path resolution and UID/GID handling in config.py
resource: agentmemory://observation/obs_mtfzyb1q_2a3a3ee4c1c9
tags: ["path resolution", "UID/GID mapping", "Docker container permission handling", "environment variable parsing", "fileread"]
timestamp: 2026-08-30T16:01:17.674917+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

The user is inspecting the path resolution and environment variable handling in the Hermes CLI configuration module. The code includes specific logic to handle user/group ownership via environment variables to support Docker volume mounting without permission issues.

## Facts
- get_config_path() returns get_hermes_home() / "config.yaml"
- get_env_path() returns get_hermes_home() / ".env"
- get_project_root() resolves to the parent of the parent directory of the current file
- _resolve_hermes_uid_gid() parses HERMES_UID and HERMES_GID environment variables for Docker compatibility
- UID/GID mapping is used to prevent PermissionError [Errno 13] in containerized environments (ref #34107)

## Concepts
- path resolution
- UID/GID mapping
- Docker container permission handling
- environment variable parsing

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 3 · Confidence: 1_
