---
type: CommandRun
title: secret-tool store/lookup fails: keyring collection locked
description: Diagnosed D-Bus session and keyring daemon availability
resource: agentmemory://observation/obs_mxuj6eu5_29f9772ae73c
tags: ["gnome-keyring", "D-Bus session bus", "secret-tool", "locked keyring collection", "pgrep -f", "Linux desktop secrets", "commandrun"]
timestamp: 2026-12-19T14:47:04.349415+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 3
confidence: 1
---
# Summary

The agent checked D-Bus session environment and keyring daemon processes, then tested secret-tool store/lookup. Storing a secret failed because the keyring collection is locked, and lookup also returned rc=1. This indicates gnome-keyring or the default collection must be unlocked, or the query should be adjusted, before secret-tool can be used.

## Facts
- DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/501/bus
- pgrep -a gnome-keyring-daemon returned an error/warning: pattern longer than 15 chars yields zero matches; suggests pgrep -f
- dbus-daemon processes running: system bus (PID 7405) and two session buses (PIDs 11498, 11506)
- secret-tool store failed: "secret-tool: Cannot create an item in a locked collection" (store_rc=1)
- secret-tool lookup failed (lookup_rc=1)
- Overall shell exit_code 0 because final echo succeeded

## Concepts
- gnome-keyring
- D-Bus session bus
- secret-tool
- locked keyring collection
- pgrep -f
- Linux desktop secrets

_Importance: 3 · Confidence: 1_
