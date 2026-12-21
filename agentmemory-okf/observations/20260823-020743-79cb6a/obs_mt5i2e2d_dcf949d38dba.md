---
type: FileRead
title: Read parked-branch strategy logic in update_cmd.py
description: Lines 6000-6110 of hermes_cli/update_cmd.py covering parked branch switch vs update_in_place routing
resource: agentmemory://observation/obs_mt5i2e2d_dcf949d38dba
tags: ["parked branch strategy", "update_in_place", "git branch switching", "self-update command", "configuration-driven behavior", "non-interactive update", "fileread"]
timestamp: 2026-08-23T07:42:53.362738+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 6
confidence: 1
---
# Summary

This read captured the decision tree for what happens when the updater finds the repository checked out on a parked branch. Merged branches are switched back, unmerged branches either switch (default, deterministic for non-interactive callers) or update in place when updates.parked_branch_strategy is "update_in_place", and dirty/unverifiable states skip the code update entirely with a loud warning and exit code 1. The in-place path adds an explicit origin/<branch> ref verification so branch typos fail loudly before the merge.

## Facts
- Routing after a parked-branch guard depends on branch content plus config key updates.parked_branch_strategy.
- Fully merged branch: switch back to the target branch (stale leftover, nothing to lose).
- Unmerged commits with strategy "switch" (default): switch to target anyway, since git checkout never discards commits; a loud "kept" notice names the branch and commit count. Chosen so non-interactive callers (desktop update button, gateway /update, cron) deterministically reach the target.
- Unmerged commits with strategy "update_in_place": a maintained custom branch (local patches on top of main) is updated IN PLACE from origin/<target>; checkout never moves, local commits survive, running code advances. --switch-branch overrides to the switch path for one run.
- Anything else (dirty, unverifiable, opted out): touch nothing, warn loudly, print "⚠ Update finished — code update SKIPPED", resume Windows gateways, and sys.exit(1) before post-update steps.
- Variables introduced: parked_branch_switched = False, in_place_update = False.
- Guard runs only when current_branch != branch and current_branch != "HEAD"; calls _m()._assess_parked_branch_switch(git_cmd, PROJECT_ROOT, current_branch, branch).
- switch_block_reason prefix "unmerged:" triggers config lookup via hermes_cli.config.load_config for updates.parked_branch_strategy (default "switch"); exceptions are logged at debug level only.
- In-place path verifies the merge source exists upstream with git rev-parse --verify --quiet origin/<branch>, because a --branch typo would otherwise only surface via checkout, which does not run on this path.
- Helper functions referenced: _print_parked_branch_skip_warning, _branch_head_suffix, _resume_windows_gateways_after_update(_windows_gateway_resume).

## Concepts
- parked branch strategy
- update_in_place
- git branch switching
- self-update command
- configuration-driven behavior
- non-interactive update

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/update_cmd.py`

_Importance: 6 · Confidence: 1_
