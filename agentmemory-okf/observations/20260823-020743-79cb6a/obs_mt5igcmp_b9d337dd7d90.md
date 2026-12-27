---
type: CommandRun
title: git tgpush --dry-run rejected: branch behind remote
description: ~/.hermes/hermes-agent push to tgunr/hermes-agent.git
resource: agentmemory://observation/obs_mt5igcmp_b9d337dd7d90
tags: ["git push", "fast-forward rejection", "remote ahead", "commandrun"]
timestamp: 2026-08-23T07:53:44.686552+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 4
confidence: 1
---
# Summary

A dry-run push of the hermes-agent repository was rejected because the local branch tip lags behind the remote. The remote contains commits not present locally, so a pull/rebase is needed before pushing.

## Facts
- git tgpush --dry-run failed to push some refs to github.com:tgunr/hermes-agent.git
- Updates were rejected because a pushed branch tip is behind its remote counterpart
- Remote has newer commits; integration requires git pull before pushing again

## Concepts
- git push
- fast-forward rejection
- remote ahead

_Importance: 4 · Confidence: 1_
