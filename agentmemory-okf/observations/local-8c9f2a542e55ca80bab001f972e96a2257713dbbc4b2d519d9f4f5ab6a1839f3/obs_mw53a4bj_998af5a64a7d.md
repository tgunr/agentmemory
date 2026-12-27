---
type: CommandRun
title: Remote backup software discovery via SSH
description: SSH to davec@192.168.88.128 searched for Backblaze and backup tools
resource: agentmemory://observation/obs_mw53a4bj_998af5a64a7d
tags: ["SSH remote command execution", "backup software discovery", "Duplicati", "macOS /Applications", "host key verification", "commandrun"]
timestamp: 2026-11-06T14:48:06.745927+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 4
confidence: 1
---
# Summary

An SSH command was run against a remote macOS host to check for Backblaze B2 configuration and backup software. The search found Duplicati installed both as a config directory in ~/.config and as an application bundle in /Applications, but no Backblaze client, configuration, or running processes were detected.

## Facts
- SSH connected to davec@192.168.88.128; ED25519 host key added to known_hosts
- ~/.config contains a "Duplicati" directory
- /Applications contains "Duplicati.app"
- No matches for backblaze/backblazeb2 in ~/.config, ~/.zshenv, or ~/.zshrc
- No rclone, restic, duplicacy, or arq matches in ~/.config
- No backblaze processes running (pgrep returned nothing)
- Exit code 1 (first grep found no matches; subsequent ls commands produced output)

## Concepts
- SSH remote command execution
- backup software discovery
- Duplicati
- macOS /Applications
- host key verification

## Files
- `~/.config`
- `~/.zshenv`
- `~/.zshrc`
- `/Applications`

_Importance: 4 · Confidence: 1_
