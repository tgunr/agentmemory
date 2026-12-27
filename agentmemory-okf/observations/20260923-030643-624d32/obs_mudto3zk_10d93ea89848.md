---
type: CommandRun
title: Checked Hermes browser config and browser-use CLI availability
description: Terminal command execution
resource: agentmemory://observation/obs_mudto3zk_10d93ea89848
tags: ["YAML configuration", "browser automation", "CLI tool discovery", "uv package manager", "commandrun"]
timestamp: 2026-09-23T08:09:34.252820+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the browser section of the Hermes YAML config, verified that no standalone browser-use CLI binary exists at the expected paths, and confirmed uv/uvx are available via pyenv shims, which could be used to run browser-use.

## Facts
- Browser config: inactivity_timeout=120, command_timeout=30, record_sessions=false, allow_private_urls=false, engine=auto, auto_local_for_private_urls=true, cdp_url empty, dialog_policy=must_respond, dialog_timeout_s=300
- Camfox settings: managed_persistence=false, user_id empty, session_key empty, adopt_existing_tab=false, rewrite_loopback_urls=false, loopback_host_alias=host.docker.internal
- cloud_provider=browser-use, use_gateway=true
- browser-use CLI not found at ~/.hermes/bin/browser-use or ~/.local/bin/browser-use
- uvx and uv available at /Users/davec/.pyenv/shims/uvx and /Users/davec/.pyenv/shims/uv

## Concepts
- YAML configuration
- browser automation
- CLI tool discovery
- uv package manager

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
