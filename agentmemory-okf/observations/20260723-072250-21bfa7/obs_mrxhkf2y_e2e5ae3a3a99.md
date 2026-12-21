---
type: CommandRun
title: SSH to pve.root: read root ZSH init and check brew
description: Ran sed on /root/.startup/zsh/root/init.zsh and zsh -ic 'which brew' via SSH
resource: agentmemory://observation/obs_mrxhkf2y_e2e5ae3a3a99
tags: ["ZSH initialization", "Homebrew / Linuxbrew", "Proxmox VE", "root shell configuration", "commandrun"]
timestamp: 2026-07-23T12:27:03.126055+00:00
source: agentmemory
session_id: 20260723_072250_21bfa7
importance: 3
confidence: 1
---
# Summary

Connected via SSH to pve.root and inspected the root ZSH initialization file at /root/.startup/zsh/root/init.zsh. The config sets up a minimal secure root PATH and Homebrew/Linuxbrew environment variables pointing to /home/linuxbrew/.linuxbrew, but brew is not actually installed or available (exit code 1). System info confirms a Proxmox VE host running Linux 6.8.12-2-pve with multiple bridged and podman network interfaces.

## Facts
- SSH target host: pve.root
- File read: /root/.startup/zsh/root/init.zsh (root-specific ZSH initialization for Linux)
- PATH includes /home/linuxbrew/.linuxbrew/bin and /home/linuxbrew/.linuxbrew/sbin
- Homebrew env vars set: HOMEBREW_PREFIX, HOMEBREW_CELLAR, HOMEBREW_REPOSITORY, HOMEBREW_NO_AUTO_UPDATE=1
- brew command not found; zsh -ic check returned exit_code 1
- OS: Linux 6.8.12-2-pve #1 SMP PREEMPT_DYNAMIC PMX x86_64 (Proxmox VE)
- Network interfaces: eno1 (192.168.88.2/24), eno2 (10.1.2.1/24), eno3 (10.1.3.1/24), vmbr0 (10.1.1.1/24), podman0 (10.88.0.1/16)
- DISPLAY is set to :0

## Concepts
- ZSH initialization
- Homebrew / Linuxbrew
- Proxmox VE
- root shell configuration

## Files
- `/root/.startup/zsh/root/init.zsh`

_Importance: 3 · Confidence: 1_
