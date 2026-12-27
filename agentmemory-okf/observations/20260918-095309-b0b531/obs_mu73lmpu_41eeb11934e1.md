---
type: CommandRun
title: SSH shadow diff reveals hermes-knowledge skill drift
description: Remote inspection on davec@10.1.2.1 comparing repo skills to ~/.hermes/skills shadows
resource: agentmemory://observation/obs_mu73lmpu_41eeb11934e1
tags: ["SSH remote command execution", "git remote repository", "directory diff / skill drift", "symlink resolution", "commandrun"]
timestamp: 2026-09-18T15:13:11.487197+00:00
source: agentmemory
session_id: 20260918_095309_b0b531
importance: 4
confidence: 1
---
# Summary

An SSH command inspected the remote hermes-knowledge repository and diffed its skills directories against shadow copies in ~/.hermes/skills. Both autonomous-ai-agents and creative skills differ, indicating drift between the canonical repository and the shadow skill installations.

## Facts
- SSH target: davec@10.1.2.1 using BatchMode=yes; exit code 0
- /home/davec/sources is a symlink to /alpha/sources
- /alpha/sources/hermes-knowledge exists and is a git repo with origin /repository/ai/hermes-knowledge.git for both fetch and push
- Shadow diff: autonomous-ai-agents DIFFERS between /alpha/sources/hermes-knowledge/skills and ~/.hermes/skills
- Shadow diff: creative DIFFERS between /alpha/sources/hermes-knowledge/skills and ~/.hermes/skills

## Concepts
- SSH remote command execution
- git remote repository
- directory diff / skill drift
- symlink resolution

## Files
- `/alpha/sources/hermes-knowledge`
- `/home/davec/sources`
- `/home/davec/.hermes/skills`

_Importance: 4 · Confidence: 1_
