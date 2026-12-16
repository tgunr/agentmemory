---
type: CommandRun
title: Inspect bootstrap scripts
description: Reading warp_sudo and install_channel_config scripts
resource: agentmemory://observation/obs_mxoq5yoy_6937bc46c321
tags: ["shell wrapper", "dependency pinning", "cargo install", "tty interaction", "bootstrap script", "commandrun"]
timestamp: 2026-12-15T13:16:03.682416+00:00
source: agentmemory
session_id: local-3792dd23d4773196901026ae79abb3ef416041ad6e2f83dc71e31d196dbaf395
importance: 5
confidence: 1
---
# Summary

The user inspected two critical bootstrap scripts in the OpenWarp repository. This reveals how the system handles privileged commands safely and how it manages pinned binary dependencies via Cargo.

## Facts
- script/warp_sudo is a shell function that wraps sudo with an interactive confirmation prompt via /dev/tty.
- The prompt can be bypassed using the WARP_SKIP_SUDO_PROMPT=1 environment variable.
- script/install_channel_config uses cargo install to pin the warp-channel-config binary to a specific git revision (e6140c3).
- install_channel_config verifies repository access via git ls-remote before attempting installation.

## Concepts
- shell wrapper
- dependency pinning
- cargo install
- tty interaction
- bootstrap script

## Files
- `~/Work/OpenWarp/script/warp_sudo`
- `~/Work/OpenWarp/script/install_channel_config`

_Importance: 5 · Confidence: 1_
