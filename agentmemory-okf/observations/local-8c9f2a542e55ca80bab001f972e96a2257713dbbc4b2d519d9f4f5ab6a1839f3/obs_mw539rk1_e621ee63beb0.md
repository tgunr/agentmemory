---
type: CommandRun
title: Search for Backblaze/B2 references in configs and apps
description: Ran grep for backblaze in dotfiles and listed backup apps in /Applications
resource: agentmemory://observation/obs_mw539rk1_e621ee63beb0
tags: ["rclone", "Backblaze B2", "backup configuration", "バックアップ設定", "commandrun"]
timestamp: 2026-11-06T14:47:50.204307+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 3
confidence: 1
---
# Summary

A terminal command searched the user's dotfiles and config directories for Backblaze/B2 references and listed backup-related applications. The only hit was a cached rclone.hcl file in a runebook/hermit source cache, suggesting rclone may be configured but not directly referencing Backblaze in the searched locations. Two backup utility apps exist in /Applications but no dedicated B2/backblaze client config was discovered.

## Facts
- Command searched ~/.config, ~/.zshenv, ~/.zshrc, and ~/bin for backblaze/backblazeb2 (case-insensitive)
- Only match found: .config/runebook/hermit/cache/sources/6682e3c492bdd27fac0db80685cb1df7bd13fda32bb9765ca15e895df13eb3cc/rclone.hcl
- No rclone, restic, duplicity, or arq directories found in ~/.config
- /Applications contains BackupLoupe.app and Duplicate File Finder.app matching backup/arq/dup/restic/rclone patterns
- No direct Backblaze B2 configuration files found in user config or shell files

## Concepts
- rclone
- Backblaze B2
- backup configuration
- バックアップ設定

## Files
- `.config/runebook/hermit/cache/sources/6682e3c492bdd27fac0db80685cb1df7bd13fda32bb9765ca15e895df13eb3cc/rclone.hcl`
- `/Applications/BackupLoupe.app`
- `/Applications/Duplicate File Finder.app`

_Importance: 3 · Confidence: 1_
