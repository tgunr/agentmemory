---
type: CommandRun
title: desktop-commander MCP configuration retrieved
description: via mcp__desktop_commander__get_config with origin llm
resource: agentmemory://observation/obs_mt7h6qef_5c1e04ee903b
tags: ["desktop-commander MCP configuration", "blocked commands security policy", "telemetry and usage statistics", "commandrun"]
timestamp: 2026-08-24T16:53:48.705040+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 4
confidence: 1
---
# Summary

The agent retrieved the desktop-commander MCP tool configuration to understand operational constraints and environment state. The config reveals a restricted command set blocking system-modifying operations, a macOS/darwin platform with zsh default shell, directory allowlist limited to /Volumes and /Users/davec, and telemetry enabled. Usage statistics show 1879 total tool calls with 64 failures.

## Facts
- blockedCommands includes mkfs, format, mount, umount, fdisk, dd, parted, diskpart, sudo, su, passwd, adduser, useradd, usermod, groupadd, chsh, visudo, shutdown, reboot, halt, poweroff, init, iptables, firewall, netsh, sfc, bcdedit, reg, net, sc, runas, cipher, takeown
- defaultShell is /bin/zsh; allowedDirectories are /Volumes and /Users/davec
- telemetryEnabled is true; fileWriteLineLimit is 50; fileReadLineLimit is 1000; version is 0.2.47; clientId is d93ed284-544c-4080-9a07-8b30f5bc357f
- systemInfo platform is darwin/macOS; defaultShell zsh; isDocker false; isContainer false
- usageStats: 1879 total tool calls, 1815 successful, 64 failed; filesystemOperations 465, terminalOperations 21, editOperations 171, searchOperations 93, configOperations 22, processOperations 5
- featureFlags: user_surveys false, onboarding_injection false, welcome_page_enabled true; experiments OnboardingPreTool and McpUiPreviews both weight 100

## Concepts
- desktop-commander MCP configuration
- blocked commands security policy
- telemetry and usage statistics

_Importance: 4 · Confidence: 1_
