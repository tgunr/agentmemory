---
type: CommandRun
title: Nested SSH ZFS snapshot command fails due to quoting
description: Double SSH hop to syncoid.polymicro.net via pve.root
resource: agentmemory://observation/obs_mve0fqxd_01071cb02ec7
tags: ["SSH command execution", "Shell quoting/escaping", "ZFS snapshot management", "Nested remote execution", "commandrun"]
timestamp: 2026-10-18T15:58:43.117945+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to remotely query ZFS snapshots and pool capacity through a double SSH hop. The command failed because nested double quotes inside `echo "=== ... ==="` broke the shell quoting, causing zsh to interpret `==` as a command. Despite the failure, the exit code was 0.

## Facts
- Command ran via `ssh pve.root` then nested `ssh root@syncoid.polymicro.net`
- Intended to list ZFS snapshots of `data1/data` and pool `data1` free space
- Failed with `zsh:1: ==; zfs list ... not found` due to nested double-quote escaping
- The inner `echo "=== ... ==="` broke outer shell quoting
- Exit code: 0, error output captured, no error field
- Workdir: /Users/davec/.hermes/profiles/systems/workspace/pveroot

## Concepts
- SSH command execution
- Shell quoting/escaping
- ZFS snapshot management
- Nested remote execution

## Files
- `/Users/davec/.hermes/profiles/systems/workspace/pveroot`

_Importance: 3 · Confidence: 1_
