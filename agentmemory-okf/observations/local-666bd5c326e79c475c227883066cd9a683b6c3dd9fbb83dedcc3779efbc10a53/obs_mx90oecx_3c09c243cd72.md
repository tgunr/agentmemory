---
type: Observation
title: Service Debugging skill loaded for local daemons
description: Skill documentation for debugging long-running local services with selective endpoint failures
resource: agentmemory://observation/obs_mx90oecx_3c09c243cd72
tags: ["service debugging", "local daemons", "systemd units", "launchd", "RuntimeDirectory", "RequiresMountsFor", "namespace isolation", "stacked mount", "observation"]
timestamp: 2026-12-04T13:26:01.137648+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 2
confidence: 1
---
# Summary

A skill view loaded the service-debugging guidance for local daemons that are running but have endpoint-specific failures or stale rebuild symptoms. The key approach is to prove the systemd unit's environment and namespace, including runtime directories, mount dependencies, and sandbox behavior, before changing application code. This matters because many such failures stem from unit configuration or mount namespace issues rather than the service itself.

## Facts
- The service-debugging skill version 1.0.0 is authored by Hermes Agent, licensed MIT, supports linux and macos, and is related to systematic-debugging.
- It targets long-running local services such as Node or Python daemons under launchd or systemd that are up but misbehave, including one endpoint returning 500, a rebuild that did not fix the symptom, failing auth, or native-module ABI errors in stderr.
- When a systemd unit dies with status=203/EXEC or ExecStartPre exit 1 while the binary exists, is executable, and runs from the shell, the unit environment or namespace is the suspect rather than the application.
- systemd-run --wait --uid=unit user cmd replays the command in a fresh transient unit; if it succeeds, stop editing the application and inspect unit config or mount view.
- A missing runtime directory can cause ExecStartPre to fail with cannot create /run/name/file: Directory nonexistent even when the directory exists on the host; fix it with a drop-in using RuntimeDirectory=name plus RuntimeDirectoryMode so systemd creates the directory in the unit namespace before ExecStartPre runs.
- If a binary, script, or log path sits on a mount, add RequiresMountsFor=path so the unit waits instead of failing; crashes only on boot often mean one path is on a late mount.
- 203/EXEC with all paths present can mean the unit view of root is wrong, such as a stacked shadow mount where findmnt -T path returns two rows for root; the zfs-storage-admin skill boot-import-recovery reference section 4 covers detection and recovery.
- Prove the unit namespace before editing the program by replaying the sandbox with systemd-run --quiet --wait --pipe -p ProtectHome=true -p ProtectSystem=full /bin/sh -c ls /usr/sbin/binary and echo SANDBOX-OK; a missing binary that exists on the host indicates a broken namespace root such as a stacked or shadow root or stale mount table, not a permissions or unit-config problem.
- systemctl daemon-reexec does not repair a broken namespace; only a reboot rebuilds the mount table. Until then a temporary drop-in with ProtectHome=false and ProtectSystem=false is a shim, remove it after reboot and re-test, and a healed sandbox prints SANDBOX-OK.
- Never inline shell logic such as command substitution, escaped dollar signs, or nested quotes in a drop-in; the skill content was truncated at this point.

## Concepts
- service debugging
- local daemons
- systemd units
- launchd
- RuntimeDirectory
- RequiresMountsFor
- namespace isolation
- stacked mount
- sandbox replay

_Importance: 2 · Confidence: 1_
