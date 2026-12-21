---
type: CommandRun
title: Inspected Hermes terminal config and profile working directories
description: Backup succeeded and main/profile configs show cwd and terminal settings
resource: agentmemory://observation/obs_mtk2r1m6_4e4ccc94f3c2
tags: ["Hermes config", "profile cwd override", "SSH terminal backend", "Docker image configuration", "profile_cwd_sync.sh", "commandrun"]
timestamp: 2026-09-02T12:30:42.411380+00:00
source: agentmemory
session_id: 20260902_071201_524efa
importance: 4
confidence: 1
---
# Summary

The command copied the Hermes config to a timestamped temporary backup and printed the terminal configuration section plus cwd entries from profile configs. This establishes the main working directory and per-profile overrides, which matters for terminal commands and profile-specific execution contexts.

## Facts
- Backed up ~/.hermes/config.yaml to /tmp/config.yaml.bak-YYYYmmdd_HHMMSS using cp -p; backup completed.
- Main terminal config uses backend: ssh, modal_mode: auto, cwd: /Users/davec, timeout: 180, persistent_shell: true, lifetime_seconds: 300, auto_source_bashrc: true, and shell_init_files containing /Users/davec/.hermes/scripts/profile_cwd_sync.sh.
- Main config container image is nikolaik/python-nodejs:python3.11-nodejs20 with container_cpu: 1, container_memory: 5120, container_disk: 51200, docker_mount_cwd_to_workspace: false, container_persistent: true.
- Profile cwd settings: ai=/Volumes/AI, cc=/Volumes/projects/CarltonCrafted, develop=/Users/davec, ollama=/Users/davec/.joe.
- The cc and develop profiles also set shell_init_files to /Users/davec/.hermes/scripts/profile_cwd_sync.sh and docker_mount_cwd_to_workspace: false.

## Concepts
- Hermes config
- profile cwd override
- SSH terminal backend
- Docker image configuration
- profile_cwd_sync.sh

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 4 · Confidence: 1_
