---
type: Observation
title: Updated user memory on hermes-agent git workflow
description: Memory entry replaced with current fork, patch-stack, and rebase workflow
resource: agentmemory://observation/obs_munyiovh_b40cadd2ed37
tags: ["git patch stack", "rebase.autoStash", "branch.main.rebase", "fork upstream workflow", "pre-push hook", "memory replacement", "observation"]
timestamp: 2026-09-30T10:23:01.226765+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

A user memory entry was replaced with updated Git workflow details for ~/.hermes/hermes-agent. The new entry documents a patch stack on local main, rebase settings, and topic-branch fixes to fork tg while origin remains unpushable upstream. The update saved successfully and the note says it is complete and should not be repeated.

## Facts
- Memory replacement for target user succeeded; entry_count is 4 and usage is 99% (1,365/1,375 chars).
- In ~/.hermes/hermes-agent, local main is a patch stack made of upstream HEAD plus personal commits.
- Git config sets branch.main.rebase=true and rebase.autoStash=true.
- Fixes are pushed as topic branches to fork tg (tgunr/hermes-agent); origin is upstream and unpushable due to a pre-push hook.
- The old local branch is retired.

## Concepts
- git patch stack
- rebase.autoStash
- branch.main.rebase
- fork upstream workflow
- pre-push hook
- memory replacement

## Files
- `~/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_
