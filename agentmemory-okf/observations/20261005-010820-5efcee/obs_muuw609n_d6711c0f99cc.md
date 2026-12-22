---
type: Observation
title: dotfile-management skill updated with zsh alias pitfalls documentation
description: skill_manage applied 4 operations across dotfile-management and shell-command-patterns skills
resource: agentmemory://observation/obs_muuw609n_d6711c0f99cc
tags: ["zsh aliases", "setopt ALIASES", "alias vs function name collision", "parse error near '()'", "dotfile management", "observation"]
timestamp: 2026-10-05T06:51:33.447000+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 5
confidence: 1
---
# Summary

The skill_manage tool updated the dotfile-management skill with detailed zsh alias collision guidance and created a new reference file explaining how setopt ALIASES causes parse errors when an alias name matches a function name, silently aborting sourced rc files. It also added verification best practices for exports, vendored files, and worktree duplicates. Lint warnings flag missing metadata fields and a now-resolved dangling reference.

## Facts
- skill_manage applied 4 operations successfully: two patches to dotfile-management, one write_file creating references/zsh-alias-pitfalls.md, one patch to shell-command-patterns
- dotfile-management patch added guidance on alias/function name collisions under setopt ALIASES, referencing references/zsh-alias-pitfalls.md
- dotfile-management patch added verification steps: fresh login shell checks, avoiding edits to vendored manager-managed files, checking worktree copies, and verifying with exec zsh -li and whence -w
- New file references/zsh-alias-pitfalls.md documents how zsh expands aliases during parsing, causing parse error near '()' and silently losing functions/hooks defined after the collision line
- Lint warnings: dangling-reference on first patch (file did not yet exist); new file missing frontmatter version/author/license/metadata.hermes.{tags, related_skills} and description too long (145 chars)

## Concepts
- zsh aliases
- setopt ALIASES
- alias vs function name collision
- parse error near '()'
- dotfile management

## Files
- `references/zsh-alias-pitfalls.md`
- `dotfile-management`

_Importance: 5 · Confidence: 1_
