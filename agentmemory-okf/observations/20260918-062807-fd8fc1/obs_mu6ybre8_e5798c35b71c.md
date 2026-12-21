---
type: CommandRun
title: Git branch and commit inspection in Hermes agent repo
description: execute_code shell inspection of ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mu6ybre8_e5798c35b71c
tags: ["git branch inspection", "git log oneline", "Hermes agent repository", "TUI gateway lease takeover", "active profile scoping", "commandrun"]
timestamp: 2026-09-18T12:45:32.911041+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 2
confidence: 1
---
# Summary

The agent inspected the Git state of the Hermes agent repository to understand active branches and recent history. The output showed multiple feature and fix branches plus recent TUI gateway lease-related commits, with main at 251e5f7c0a. This provides context for ongoing branch work and repository state.

## Facts
- Executed git branch -v | head -10 and git log --oneline -3 in ~/.hermes/hermes-agent via execute_code terminal; command succeeded with 11.59 seconds duration and 1551 stdout bytes.
- main is at 251e5f7c0a with commit message refactor(tui_gateway): one lease-metadata constructor, takeover selector/effector split, mark clears on re-own.
- Recent main log includes 8039bb1e61 fix(tui_gateway): lease takeover stays within the profile and spares the new owner's row, and 3ca367ad80 fix(tui_gateway): a chat restored under a new runtime takes over its own detached lease.
- ai/fix-profile-sidebar-refresh is at 9a96b733ab with fix(projects): scope discovered_repos by active profile.
- feat/apple-foundation-models-support is at af4b7b9584 with feat: minimal system prompt for Apple Foundation Models.
- fix/bluebubbles-standalone-send-port-collision is at 3ea6b24480 with fix(bluebubbles): skip inbound webhook listener on standalone/cron send.
- fix/desktop-forget-dead-remembered-session is at 73679751db with fix(desktop): forget a remembered last-session id that 404s on every profile.
- fix/gateway-profile-terminal-cwd is at f7d0c6c054 and is ahead 8, with chore: regenerate pnpm lockfiles for pnpm@10.13.1.
- local is at b41e80da52 with Merge remote-tracking branch 'origin/main' into local; local-old-2026-08-02 is at 72d0c74cd8 and is ahead 13 behind 10719 with test; main-old-2026-08-02 is at cde179fefd with fix(desktop): repair merge drift so vite build passes; route_command is at 769ca57fd3 with feat(cli): add /route command and improve cwd resolution.

## Concepts
- git branch inspection
- git log oneline
- Hermes agent repository
- TUI gateway lease takeover
- active profile scoping

## Files
- `~/.hermes/hermes-agent`

_Importance: 2 · Confidence: 1_
