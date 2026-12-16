---
type: CommandRun
title: Inspect resolve_common_skills script and Rust fingerprints
description: Examining skill resolution logic and build metadata
resource: agentmemory://observation/obs_mxos6lsc_c56e71f1919a
tags: ["bash script execution", "remote script fetching", "Rust compilation fingerprints", "feature flags", "agent_mode", "commandrun"]
timestamp: 2026-12-15T14:12:32.844181+00:00
source: agentmemory
session_id: local-8ac1c92c2489f843100d4d2e088f862fa0317ad277153f7e1840de6ea12a9cb5
importance: 4
confidence: 1
---
# Summary

The user inspected the shell script responsible for resolving common skills and examined the Rust build fingerprints. This helps understand how skills are dynamically loaded and what specific agent features are enabled in the current build.

## Facts
- The script `script/resolve_common_skills` handles skill resolution via local execution or remote fetching from `warpdotdev/common-skills`.
- It uses `curl` to fetch remote scripts if a local executable is not found in `WARP_COMMON_SKILLS_SCRIPTS_DIR`.
- Rust compilation fingerprints are stored in `target/debug/.fingerprint`.
- Detected active Rust features include: `agent_mode`, `agent_harness`, `agent_view`, and `agent_mode_computer_use`.

## Concepts
- bash script execution
- remote script fetching
- Rust compilation fingerprints
- feature flags
- agent_mode

## Files
- `~/work/OpenWarp/script/resolve_common_skills`
- `target/debug/.fingerprint/`

_Importance: 4 · Confidence: 1_
