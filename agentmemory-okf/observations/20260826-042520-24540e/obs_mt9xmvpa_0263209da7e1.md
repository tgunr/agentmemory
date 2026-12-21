---
type: CommandRun
title: Investigated hermes-webui git remote, branch, and ~/.hermes/webui relationship
description: Terminal command compared ~/hermes-webui and ~/.hermes/webui git state and contents
resource: agentmemory://observation/obs_mt9xmvpa_0263209da7e1
tags: ["git remote", "git submodule", "repository structure", "git toplevel", "commandrun"]
timestamp: 2026-08-26T10:09:48.279126+00:00
source: agentmemory
session_id: 20260826_042520_24540e
importance: 5
confidence: 1
---
# Summary

Ran a diagnostic terminal command to compare ~/hermes-webui with ~/.hermes/webui. Discovered they are distinct: ~/hermes-webui is a separate GitHub-tracked repo on master, while ~/.hermes/webui is a subdirectory of the ~/.hermes repo containing runtime data, not source code. ~/.hermes also tracks a hermes-agent submodule with uncommitted changes.

## Facts
- ~/hermes-webui is a git repo on branch master with origin remote https://github.com/nesquena/hermes-webui (fetch and push)
- ~/.hermes/webui is a real directory (not a symlink) inside the ~/.hermes git repo; its git toplevel is /Users/davec/.hermes
- ~/.hermes has a submodule hermes-agent at commit 3c3f0c841796c9241fae0422f4db6ab8e0e246b9 with local modifications (+ prefix)
- ~/.hermes/webui's last commit is f4e4907 fix(classify): honor HERMES_HOME in apply_classify.py
- ~/.hermes/webui contains runtime data (attachments, sessions, settings.json, models_cache, extensions, logs)
- ~/hermes-webui contains source code (api/, AGENTS.md, ARCHITECTURE.md, bootstrap.py, CHANGELOG.md, etc.)

## Concepts
- git remote
- git submodule
- repository structure
- git toplevel

## Files
- `/Users/davec/hermes-webui`
- `/Users/davec/.hermes/webui`
- `/Users/davec/.hermes`

_Importance: 5 · Confidence: 1_
