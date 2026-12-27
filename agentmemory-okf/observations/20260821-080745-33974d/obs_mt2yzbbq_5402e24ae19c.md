---
type: CommandRun
title: Git status and recent commits in ~/.hermes/skills
description: Working tree has uncommitted changes and untracked files; branch ahead by 1 commit
resource: agentmemory://observation/obs_mt2yzbbq_5402e24ae19c
tags: ["git status", "uncommitted changes", "commandrun"]
timestamp: 2026-08-21T13:13:04.786826+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 3
confidence: 1
---
# Summary

Checked git status and recent commit history in ~/.hermes/skills. The working tree has unstaged modifications to config.yaml, hermes-agent, and curator ledger, plus several untracked scraper scripts and skill directories. Branch is one commit ahead of origin.

## Facts
- Branch master is ahead of origin/master by 1 commit
- Modified (not staged): ../config.yaml, ../hermes-agent (new commits), .curator_ledger.jsonl
- Untracked: ../scripts/{homemade_downloader.py, homemade_state.json, homemadetools_scrape.log, homemadetools_scraper.py, ht_state.py}
- Untracked dirs: apple/apple-notes/, productivity/web-scraping/, integrations/kilo-code-integration/references/macmlx-provider-timeout.md
- Latest commit: 8053b52 chore: update 5 file(s) in .hermes

## Concepts
- git status
- uncommitted changes

## Files
- `~/.hermes/skills`

_Importance: 3 · Confidence: 1_
