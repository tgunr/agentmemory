---
type: Search
title: Config search finds gateway profile fallback and Docker uid mapping
description: Searched Hermes agent codebase for profile config loading patterns
resource: agentmemory://observation/obs_mta0foy9_a81acff86644
tags: ["configuration profile loading", "Docker uid/gid mapping", "profile namespace directory permissions", "search"]
timestamp: 2026-08-26T11:28:11.791096+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 4
confidence: 1
---
# Summary

A file search for profile configuration patterns in the Hermes agent codebase returned matches in gateway/config.py and hermes_cli/config.py. The gateway config handles nested fallback sources where top-level keys win over nested gateway.* keys, mapping YAML config to GatewayConfig schema. The CLI config documents Docker uid/gid mapping for profile namespace directories under profiles/<name>/, noting chown requirements to prevent PermissionError when running as non-root users.

## Facts
- Search returned 22 total matches across config.py files
- gateway/config.py line 1422: gateway_section = yaml_cfg.get("gateway"), maps config.yaml keys to GatewayConfig.from_dict() schema with top-level overriding nested gateway.* keys
- hermes_cli/config.py lines 740-750: Docker containers set uid/gid env vars to map in-container users to host users for volume-mounted state file ownership
- hermes_cli/config.py: profile namespaces under profiles/<name>/ require chown to avoid PermissionError [Errno 13] when directories land as root:root and block uid-mapped workers; references issue #34107

## Concepts
- configuration profile loading
- Docker uid/gid mapping
- profile namespace directory permissions

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/config.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 4 · Confidence: 1_
