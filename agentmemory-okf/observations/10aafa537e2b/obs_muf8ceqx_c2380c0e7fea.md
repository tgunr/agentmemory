---
type: Search
title: Searched docs and git history for "bang" command references
description: Ran grep on website docs and git log --grep=bang in Hermes agent repo
resource: agentmemory://observation/obs_muf8ceqx_c2380c0e7fea
tags: ["bang commands", "shell command execution", "security environment passthrough", "TUI command routing", "search"]
timestamp: 2026-09-24T07:48:08.666064+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Searched the Hermes repository documentation and git history for "bang" to understand how bang/shell commands are handled. Found that bang commands are treated as child subprocesses subject to security env passthrough rules in Buzz sessions, with Windows shebang resolution handled via .cmd shims, and git history shows TUI routing and CLI sanitizer fixes related to bang commands.

## Facts
- security.md:603 documents that bang `!` commands are child processes that receive BUZZ_* env vars when spawned from a Buzz session, alongside search workers, computer-use driver, and script runners
- cron-script-only.md:163 notes shebangs are intentionally not honoured to keep interpreter surface small
- windows-native.md:222 and :296 discuss `.cmd` shim resolution for shebang scripts on Windows via shutil.which/PATHEXT
- git log commit 0f4430b518: "fix(tui): route remote completion and bang commands"
- git log commit 7df20a670d: "fix(cli): fail closed without bang shell sanitizer"

## Concepts
- bang commands
- shell command execution
- security environment passthrough
- TUI command routing

## Files
- `website/docs/user-guide/security.md`
- `website/docs/guides/cron-script-only.md`
- `website/docs/user-guide/windows-native.md`

_Importance: 4 · Confidence: 1_
