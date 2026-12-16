---
type: CommandRun
title: Inspect bootstrap and macOS setup scripts
description: Examining project initialization and platform-specific setup
resource: agentmemory://observation/obs_mxoq35ua_31653f7d8d1f
tags: ["bootstrap script", "environment provisioning", "platform-specific installation", "Rust toolchain setup", "agent skills management", "commandrun"]
timestamp: 2026-12-15T13:13:52.978194+00:00
source: agentmemory
session_id: local-3792dd23d4773196901026ae79abb3ef416041ad6e2f83dc71e31d196dbaf395
importance: 5
confidence: 1
---
# Summary

The user inspected the project's bootstrap mechanism to understand how the development environment is initialized. The scripts handle platform detection (macOS/Linux) and manage dependencies including Rust, Docker, and gcloud.

## Facts
- The `script/bootstrap` script dispatches to platform-specific install scripts.
- It supports environment variables like `WARP_SKIP_SUDO_PROMPT` and `WARP_COMMON_SKILLS_INSTALL_TARGET` for unattended environments.
- macOS bootstrap steps include configuring Xcode, installing Cargo, Homebrew, PowerShell, Docker, gcloud, and the aarch64-apple-darwin Rust target.
- Linux bootstrap steps include apt updates, dependency installation, and linuxdeploy setup.
- The system uses `warpdotdev/common-skills` for agent skill management.

## Concepts
- bootstrap script
- environment provisioning
- platform-specific installation
- Rust toolchain setup
- agent skills management

## Files
- `script/bootstrap`
- `script/macos/bootstrap`

_Importance: 5 · Confidence: 1_
