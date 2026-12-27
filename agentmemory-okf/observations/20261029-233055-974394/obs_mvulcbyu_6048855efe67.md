---
type: CommandRun
title: Inspect hermes-agent remotes and branch status
description: Checked git remotes and pre-push hook presence in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mvulcbyu_6048855efe67
tags: ["git remotes", "git branch tracking", "pre-push hooks", "blobless clone", "commandrun"]
timestamp: 2026-10-30T06:28:15.122385+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 3
confidence: 1
---
# Summary

The command inspected the hermes-agent repository configuration and branches to understand remotes and divergence. It showed two remotes, an upstream origin and a tg fork, and a main branch substantially diverged from tg/main. This context matters for interpreting subsequent git operations and hook checks.

## Facts
- origin is https://github.com/NousResearch/hermes-agent.git for fetch and push, configured as a blob:none partial clone.
- tg is git@github.com:tgunr/hermes-agent.git for fetch and push.
- The ls check for .git/hooks/pre-push produced no output, indicating no pre-push hook file was listed.
- main is at 088f657ecf and tracks tg/main with ahead 9738 and behind 189.
- local is at b41e80da52 and includes a merge of origin/main into local; local-old-2026-08-02 is at 72d0c74cd8.

## Concepts
- git remotes
- git branch tracking
- pre-push hooks
- blobless clone

## Files
- `~/.hermes/hermes-agent`
- `~/.hermes/hermes-agent/.git/hooks/pre-push`

_Importance: 3 · Confidence: 1_
