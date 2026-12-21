---
type: CommandRun
title: Inspect Hermes configuration and backup
description: Read lines 230-270 of config.yaml and checked for a backup file
resource: agentmemory://observation/obs_mudtv4rk_1d8b8bf06d7a
tags: ["Hermes configuration", "Docker volume configuration", "web search backend", "browser automation", "checkpoint snapshots", "config backup", "commandrun"]
timestamp: 2026-09-23T08:15:01.851633+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 3
confidence: 1
---
# Summary

Inspected Hermes configuration lines 230-270 to review Docker, web, browser, and checkpoint settings. The config shows no Docker volumes or workspace mounting, a brave-free web backend, disabled browser session recording and private URL access, and checkpoint pruning with 7-day retention. A backup of the config exists, which is relevant for rollback if these settings are changed.

## Facts
- Read /Users/davec/.hermes/config.yaml lines 230-270; command exited 0.
- Docker settings: docker_volumes is empty, docker_mount_cwd_to_workspace is false, docker_extra_args is empty, and docker_run_as_host_user is false.
- Shell setting: persistent_shell is true with lifetime_seconds 300.
- Web settings: backend is brave-free; search_backend and extract_backend are empty; use_gateway is true; password is an environment-variable placeholder shown redacted.
- Browser settings: inactivity_timeout 120, command_timeout 30, record_sessions false, allow_private_urls false, engine auto, auto_local_for_private_urls true, cdp_url empty, dialog_policy must_respond, dialog_timeout_s 300.
- Camofox settings: managed_persistence false, user_id empty, session_key empty, adopt_existing_tab false, rewrite_loopback_urls false, loopback_host_alias host.docker.internal; cloud_provider browser-use; use_gateway true.
- Checkpoint settings: enabled true, max_snapshots 20, max_total_size_mb 500, max_file_size_mb 10, auto_prune true, retention_days 7, min_interval_hours 24, delete_orphans true.
- file_read_max_chars is 100000.
- A backup exists at /Users/davec/.hermes/config.yaml.bak, mode -rw-------@, owner davec:staff, size 27026 bytes, dated Aug 16 05:19.

## Concepts
- Hermes configuration
- Docker volume configuration
- web search backend
- browser automation
- checkpoint snapshots
- config backup

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/config.yaml.bak`

_Importance: 3 · Confidence: 1_
