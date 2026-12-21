---
type: decision
title: User chose "tg-main" as local working branch name
description: Naming decision to avoid shadowing origin/main remote-tracking ref
resource: agentmemory://observation/obs_mt5ibiaq_bb53c48f1b18
tags: ["git branch naming", "remote-tracking ref", "parked_branch_strategy update_in_place", "Hermes update", "git push to fork", "decision"]
timestamp: 2026-08-23T07:49:58.745292+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 6
confidence: 1
---
# Summary

The agent asked the user to name the local working branch given that Hermes update (parked_branch_strategy=update_in_place) merges origin/main into the checked-out branch provided it is not literally "main". The user picked "tg-main", preserving their "tg" naming convention while avoiding the git ref ambiguity of a slash-containing "tg/main". This determines the branch used for in-place updates and pushing to the fork.

## Facts
- User selected "tg-main (no slash)" from three offered options
- Rejected "local-main" (was recommended for clean name and no collision)
- Rejected "tg/main" (literal) because it shadows the remote-tracking ref and complicates pushing
- Constraint: Hermes update with parked_branch_strategy=update_in_place merges origin/main into whichever branch is checked out, as long as it is not "main"
- Remote/fork is named "tg"

## Concepts
- git branch naming
- remote-tracking ref
- parked_branch_strategy update_in_place
- Hermes update
- git push to fork

_Importance: 6 · Confidence: 1_
