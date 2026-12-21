---
type: CommandRun
title: Inspected ~/.hermes git remote, branch, submodules, and tracked files
description: Terminal command run to understand home repository structure and hermes-agent tracking
resource: agentmemory://observation/obs_mt9xj9ju_c8f7a665ba81
tags: ["git submodule", "home repository", "git remote", "commandrun"]
timestamp: 2026-08-26T10:06:59.607808+00:00
source: agentmemory
session_id: 20260826_042520_24540e
importance: 4
confidence: 1
---
# Summary

Ran a git inspection command against ~/.hermes to determine its remote, branch, submodule configuration, and top-level tracked categories. The home repo is on branch master with origin at ssh://pve.local/repository/ai/hermes.git, declares hermes-agent as a git submodule, and tracks it as a single top-level path alongside a large skills directory. This matters because it confirms hermes-agent is managed both as a submodule and referenced through skill documentation within the home repo.

## Facts
- Remote origin: ssh://pve.local/repository/ai/hermes.git (fetch and push)
- Current branch: master
- .gitmodules declares submodule "hermes-agent" at path hermes-agent, URL https://github.com/tgunr/hermes-agent.git
- hermes-agent is tracked as one top-level entry by the home repo
- Home repo tracks 635 skills, 21 scripts, 4 memories, 2 plugins, 1 hermes-agent, 1 config.yaml, 1 .gitmodules, 1 .gitignore
- Additional hermes-agent reference files exist under skills/autonomous-ai-agents/hermes-agent/

## Concepts
- git submodule
- home repository
- git remote

## Files
- `/Users/davec/.hermes`
- `/Users/davec/.hermes/.gitmodules`

_Importance: 4 · Confidence: 1_
