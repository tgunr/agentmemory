---
type: FileRead
title: Read gateway/config_loader.py lines 30-148
description: Legacy JSON config loader and top-level key bridging logic
resource: agentmemory://observation/obs_mxma9ghh_1008dd8b858c
tags: ["config loader", "top-level key bridging", "gateway config", "env var bridging", "fileread"]
timestamp: 2026-12-13T20:15:20.501073+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

Inspected the middle section of config_loader.py covering legacy JSON loading and the top-level key bridging mechanism. The bridge converts nested gateway.* config into flat gw_data and tracks whether GATEWAY_ALLOW_ALL_USERS was set by the bridge itself so reloads and child processes handle it correctly.

## Facts
- File: ~/.hermes/hermes-agent/gateway/config_loader.py, lines 30-148
- Legacy config loaded from JSON with utf-8-sig encoding; returns {} on missing/invalid file
- Top-level settings may also be nested under gateway: key; loader builds flat gw_data and never forwards yaml gateway: section
- Bridge modes documented: presence, gwdata, none, dict, nested
- _BRIDGED_ALLOW_ALL_USERS flag distinguishes bridge-owned GATEWAY_ALLOW_ALL_USERS env writes from operator-set values
- Helper functions: bridged_allow_all_users(), _set_bridged_allow_all(), drop_bridged_env(), _quick_commands_ok(), _dm_behavior_choice(), _presence()
- _TOPLEVEL_BRIDGE tuple maps yaml keys to gw_data keys with mode/accept/transform metadata

## Concepts
- config loader
- top-level key bridging
- gateway config
- env var bridging

## Files
- `~/.hermes/hermes-agent/gateway/config_loader.py`

_Importance: 3 · Confidence: 1_
