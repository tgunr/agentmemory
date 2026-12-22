---
type: file_edit
title: Patched hermes-multi-machine-sync skill with fleet sync procedure
description: skill_manage post_tool_call hook
resource: agentmemory://observation/obs_mvwzhrp2_1325cacff725
tags: ["multi-machine sync", "git rebase", "hermes update", "codesign", "SSH quoting pitfall", "file_edit"]
timestamp: 2026-10-31T22:39:55.763053+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 5
confidence: 1
---
# Summary

A documentation patch was applied to the hermes-multi-machine-sync skill, inserting a detailed procedure for synchronizing Desktop clients and gateway backends across hosts. It covers git sync ordering, stash/rebase safety, hermes update flags, macOS codesign workarounds, verification steps, and an SSH quoting bug where backgrounded terminals strip quotes causing remote commands to run locally.

## Facts
- Tool: skill_manage; action: patch on skill name "hermes-multi-machine-sync"
- old_string was "## Pitfalls"; new_string inserted a full multi-host sync procedure before that heading
- Procedure covers git fetch/ahead-behind measurement, stash workflow, rebase-or-abort-with-wip-branch, hermes update flags, Desktop npm ci/pack, codesign CSC_IDENTITY_AUTO_DISCOVERY workaround, verification via git log/hermes --version/grep marker, and SSH quoting pitfall with stdin workaround
- Result: success true, operations_applied 1, file_path null

## Concepts
- multi-machine sync
- git rebase
- hermes update
- codesign
- SSH quoting pitfall

## Files
- `hermes-multi-machine-sync`

_Importance: 5 · Confidence: 1_
