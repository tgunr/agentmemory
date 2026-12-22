---
type: CommandRun
title: Inspect git config for hermes-webui and hermes-agent repos
description: Terminal command checking branches, remotes, and push settings
resource: agentmemory://observation/obs_mt9y7ocl_85b4ce2e23d1
tags: ["git configuration", "git remotes", "git branches", "repository mirroring", "commandrun"]
timestamp: 2026-08-26T10:25:58.530116+00:00
source: agentmemory
session_id: 20260826_042520_24540e
importance: 5
confidence: 1
---
# Summary

A terminal command inspected git state for two repositories to compare their branch, remote, and push configuration. hermes-webui is clean on master tracking origin, while hermes-agent has two remotes (origin and tg), multiple local branches, and its checked-out tg-main branch is ahead 4 and behind 284 relative to origin/main. This information establishes the baseline for mirroring or syncing work between the repos.

## Facts
- hermes-webui at /Users/davec/hermes-webui is on master e168b67e, clean, tracking origin/master
- hermes-webui origin remote is https://github.com/nesquena/hermes-webui for fetch and push
- hermes-webui push.default=upstream, push.autosetupremote=true/on
- hermes-agent at /Users/davec/.hermes/hermes-agent current branch is tg-main at 3c3f0c8417 [origin/main: ahead 4, behind 284]
- hermes-agent remotes: origin https://github.com/NousResearch/hermes-agent.git and tg git@github.com:tgunr/hermes-agent.git
- hermes-agent branches include main [tg/main: ahead 68, behind 1], tg-main, local, route_command, and several fix branches
- hermes-agent push config matches webui: push.default=upstream, push.autosetupremote=on

## Concepts
- git configuration
- git remotes
- git branches
- repository mirroring

## Files
- `/Users/davec/hermes-webui`
- `/Users/davec/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_
