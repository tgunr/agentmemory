---
type: Search
title: searched himalaya config files for mailbox.alias and account sections
description: Tool: search_files on /opt/homebrew/Cellar/himalaya with pattern mailbox.alias|\[accounts
resource: agentmemory://observation/obs_mx7fvypp_8b23738919bd
tags: ["himalaya email client configuration", "mailbox.alias configuration", "TOML account section flattening", "CLI tool configuration migration", "search"]
timestamp: 2026-12-03T10:56:15.997522+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 5
confidence: 1
---
# Summary

A file search was performed on the himalaya installation to locate mailbox.alias and account section references. The search revealed configuration patterns in README.md and breaking changes in CHANGELOG.md, most notably that account tables must be renamed from [my-account] to [accounts.my-account] due to a clap TOML parsing bug.

## Facts
- Searched /opt/homebrew/Cellar/himalaya for pattern mailbox.alias|\[accounts
- Found 19 total matches across README.md and CHANGELOG.md
- README.md contains [accounts.proton], [accounts.fastmail], [accounts.gmail], [accounts.outlook], [accounts.posteo], [accounts.icloud] sections
- README.md defines mailbox.alias entries (inbox, sent, drafts, trash, archive) for Gmail accounts
- CHANGELOG.md documents that account configs must now be prefixed: [my-account] becomes [accounts.my-account] due to clap bug
- CHANGELOG.md notes mailbox-alias resolution now applies across all shared messages subcommands

## Concepts
- himalaya email client configuration
- mailbox.alias configuration
- TOML account section flattening
- CLI tool configuration migration

## Files
- `/opt/homebrew/Cellar/himalaya/2.1.0/README.md`
- `/opt/homebrew/Cellar/himalaya/2.1.0/CHANGELOG.md`

_Importance: 5 · Confidence: 1_
