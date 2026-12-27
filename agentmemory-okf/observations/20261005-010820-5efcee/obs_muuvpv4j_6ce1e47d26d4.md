---
type: CommandRun
title: Verified hermes-agent clone absence and zsh symlink
description: Post-tool-call terminal inspection of install dir and dotfiles
resource: agentmemory://observation/obs_muuvpv4j_6ce1e47d26d4
tags: ["file symlink", "inode equality", "dotfiles management", "commandrun"]
timestamp: 2026-10-05T06:39:00.304825+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 4
confidence: 1
---
# Summary

Checked whether the install directory held a hermes-agent clone; it does not, while ~/.hermes/hermes-agent exists separately. Confirmed ~/.config/zsh symlinks to ~/.startup/zsh with matching inodes for aliases.zsh, indicating the zsh config is shared via symlink.

## Facts
- Directory ~/jo/installs/977a2b64e85cdb79 contains .install.lock, environments, pm-runtime, facts.json, source-completion-pending but no hermes-agent subdirectory
- ~/.hermes/hermes-agent exists with inode 554590498
- ~/.config/zsh is a symlink to /Users/davec/.startup/zsh
- ~/.config/zsh/darwin/aliases.zsh and ~/.startup/zsh/darwin/aliases.zsh share the same inode 849498813

## Concepts
- file symlink
- inode equality
- dotfiles management

## Files
- `/Users/davec/jo/installs/977a2b64e85cdb79`
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.config/zsh`
- `/Users/davec/.startup/zsh/darwin/aliases.zsh`

_Importance: 4 · Confidence: 1_
