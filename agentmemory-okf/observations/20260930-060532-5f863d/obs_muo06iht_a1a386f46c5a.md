---
type: Search
title: Inspect Hermes profile configurations
description: Searching for shell initialization files and messaging settings in Hermes profiles
resource: agentmemory://observation/obs_muo06iht_a1a386f46c5a
tags: ["shell initialization", "profile configuration", "YAML configuration", "hermes profiles", "search"]
timestamp: 2026-09-30T11:09:32.319712+00:00
source: agentmemory
session_id: 20260930_060532_5f863d
importance: 3
confidence: 1
---
# Summary

The user performed a grep search across various Hermes profile configuration files to identify how shell initialization is handled and to find messaging-related configurations. This helps understand the environmental setup for different Hermes profiles.

## Facts
- Most profiles use "/Users/davec/.hermes/scripts/profile_cwd_sync.sh" as a shell_init_file.
- The 'develop' profile contains 'messaging' entries at lines 963 and 996 of its config.yaml.
- Profiles include settings for home_mode, auto_source_bashrc, docker_forward_env, and container_cpu.

## Concepts
- shell initialization
- profile configuration
- YAML configuration
- hermes profiles

## Files
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/designer/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/personal/config.yaml`
- `/Users/davec/.hermes/profiles/ranch/config.yaml`
- `/Users/davec/.hermes/profiles/shop/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
