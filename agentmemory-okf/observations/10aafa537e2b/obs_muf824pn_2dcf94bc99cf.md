---
type: CommandRun
title: Git inspection of local branch and stash state
description: Checked /Users/davec/.hermes/hermes-agent branch divergence and stashes before a local checkout.
resource: agentmemory://observation/obs_muf824pn_2dcf94bc99cf
tags: ["git branch divergence", "git stash", "git rev-list --left-right --count", "dirty tree checkout", "Hermes agent repository", "commandrun"]
timestamp: 2026-09-24T07:40:09.175815+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Inspected the Hermes agent repo to assess whether a `local` branch could be checked out despite a dirty tree. `local` exists but is heavily diverged from `main` (8678 main-only versus 16 local-only commits), with top commit b41e80da52. Seven stashes are present, including WIP on main and local, so checkout and stash handling need care.

## Facts
- Repository inspected: /Users/davec/.hermes/hermes-agent.
- Branch `local` exists, along with `local-old-2026-08-02`; many remote-tracking branches also exist.
- `git rev-list --left-right --count main...local` returned `8678 16`: 8678 main-only commits and 16 local-only commits.
- Top local commit is `b41e80da52`, a merge of remote-tracking branch `origin/main` into `local`; subsequent commits include `f58fcc8118` (contributor email mapping for salvaged #92934), `41e6b60249` (update plan-kind invariant test), `1cce7c6dd8` (unmapped gateway fleet check fix), and `b8e3c5c700` (fleet-probe runtime expectation scoped to gateway-kind plan records).
- Seven stashes are present: stash@{0} is WIP on main at 251e5f7c0a for a tui_gateway lease-metadata constructor and takeover selector/effector split; stash@{1} is WIP on local at b41e80da52; stash@{2} is On origin/main; stash@{3} is On origin/main from main; stash@{4} is On my_main; stash@{5} is an auto stash before cherry pick of test(cli): add tests for /shell slash command; stash@{6} is On upstream/main before checking out HEAD.
- Command exited 0; the command did not report working-tree dirty status.

## Concepts
- git branch divergence
- git stash
- git rev-list --left-right --count
- dirty tree checkout
- Hermes agent repository

_Importance: 4 · Confidence: 1_
