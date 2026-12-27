---
type: CommandRun
title: Inspected basic-memory vault for note format and wikilinks
description: Terminal scan of /Users/davec/basic-memory Markdown notes
resource: agentmemory://observation/obs_mtg1p8hj_f1d45466defa
tags: ["Obsidian vault", "Markdown notes", "YAML frontmatter", "wikilinks", "GitHub Personal Access Tokens", "basic-memory", "commandrun"]
timestamp: 2026-08-30T16:50:13.684103+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

A terminal probe of the basic-memory Obsidian vault found a sensitive GitHub token note and showed that Markdown notes use YAML frontmatter, while wikilinks are currently absent. This helps characterize the vault structure and warns that secret material may be stored directly in notes, so token handling should remain cautious.

## Facts
- The scan followed symlinks and excluded .obsidian directories when finding Markdown files under /Users/davec/basic-memory.
- The first matching note was /Users/davec/basic-memory/config/keys/GitHub Tokens.md.
- That note starts with YAML frontmatter containing title: GitHub Tokens, type: note, and permalink: config/keys/git-hub-tokens.
- The note documents GitHub Personal Access Tokens for Homebrew GitHub API access and Xcode integration, including variables HOMEBREW_GITHUB_API_TOKEN, GITHUB_TOKEN_XCODE, and GITHUB_TOKEN_ALL_ACCESS.
- Token values appeared truncated in the command output; full secrets were not reproduced.
- A wikilink scan reported 0 Markdown files containing [[ syntax.
- A frontmatter scan reported 183 Markdown files whose first line begins with ---.

## Concepts
- Obsidian vault
- Markdown notes
- YAML frontmatter
- wikilinks
- GitHub Personal Access Tokens
- basic-memory

## Files
- `/Users/davec/basic-memory/config/keys/GitHub Tokens.md`

_Importance: 5 · Confidence: 1_
