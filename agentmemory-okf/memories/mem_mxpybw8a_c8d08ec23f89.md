---
type: Fact
title: # Run final smoke test and document results

source: hermes
session_id: local-1c
description: # Run final smoke test and document results

source: hermes
session_id: local-1c07f48a12a889e7ada40a97dbc3f418e840ed9b6d6a76c8958aa67c1f026026
resource: hermes://session/local-1c07f48a12a889e7ada40a97
resource: agentmemory://memory/mem_mxpybw8a_c8d08ec23f89
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes/kanban/workspaces/t_86c71b3d"]
timestamp: 2026-12-16T09:52:19.935Z
source: agentmemory
strength: 7
---
# Content

# Run final smoke test and document results

source: hermes
session_id: local-1c07f48a12a889e7ada40a97dbc3f418e840ed9b6d6a76c8958aa67c1f026026
resource: hermes://session/local-1c07f48a12a889e7ada40a97dbc3f418e840ed9b6d6a76c8958aa67c1f026026

# Conversation

- **Session ID:** `local-1c07f48a12a889e7ada40a97dbc3f418e840ed9b6d6a76c8958aa67c1f026026`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-15T14:31:32Z
- **Ended:** 2026-12-15T14:48:50Z
- **Messages:** 33
- **CWD:** `/Users/davec/.hermes/kanban/workspaces/t_86c71b3d`
- **Tokens:** 89581 in / 16233 out

---

### 👤 User — 2026-12-15T14:31:49Z

# Kanban task t_86c71b3d: Run final smoke test and document results

Assignee: default
Status:   running
Workspace: scratch @ /Users/davec/.hermes/kanban/workspaces/t_86c71b3d

## Body
Work in ~/Work/OpenWarp. Perform a final clean build-and-launch verification from the current branch: run the build command, launch OpenWarp, and confirm the smoke test. Capture exact commands, observed output, and remaining warnings. Summarize all changes with git diff --stat and key file names. Produce a short handoff covering how to build, how to launch, and known issues. Acceptance: reproducible build and launch steps are documented, and unresolved problems are clearly called out.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_439f5073 (completed just now)
OpenWarp launched and stayed up: WarpOss GUI window is on screen, the zsh shell bootstrapped successfully, and the process has been running 11+ minutes with no crash or panic. The startup blocker was the macOS keychain ACL prompt (ad-hoc signed binary → new cdhash each build), which a human approved; no repository source changes were needed. CLI smoke paths (`--help`, `--version`, `completions zsh`, `dump-settings-schema`) all exit 0; `whoami`/`mcp list`/`model list` correctly report "not logged in" since no account is configured for this OSS build.
_metadata_: `{"artifact": "/Users/davec/Work/OpenWarp/target/debug/bundle/osx/WarpOss.app", "artifact_binary": "Contents/MacOS/warp-oss", "branch": "local", "bundle_id": "dev.warp.WarpOss", "cli_smoke": {"--help": 0, "--version": "Oz <unknown>", "completions zsh": 0, "dump-settings-schema": 0, "mcp list": "not logged in (expected)", "model list": "not logged in (expected)", "whoami": "not logged in (expected, no account)"}, "git_status": "only skills-lock.json modified (pre-existing, unchanged by this task)", "head": "af65de316", "launch_command": "open target/debug/bundle/osx/WarpOss.app", "log": "~/Library/Logs/warp-oss.log", "log_errors": 0, "log_panics": 0, "notes": ["A pre-existing warp-oss process from 08:20 (pid 12366) shows the GUI running with an onscreen window and a bootstrapped shell.", "The `no such table: welcome_panes` errors live in ~/Library/Logs/openwarp.log from the installed OpenWarp.app, not in this build's warp-oss.log; the 2026-06-13 drop migration is applied in the OSS database.", "This checkout builds WarpOss without the OpenWarp BYOP Providers UI (documented by parent task t_34d2a8dc)."], "pids": [12366, 12412], "runtime_blocker": "Startup hung in SecKeychainFindGenericPassword on the main thread waiting for a macOS keychain ACL prompt owned by SecurityAgent; approved by the user at 08:15-08:16. Ad-hoc signature means the cdhash changes each rebuild, so the prompt recurs after every rebuild until signed with a stable Apple Development identity.", "shell": "/bin/zsh (session SessionId(6049722136809624659))", "shell_bootstrapped": true, "skill_updated": "openwarp-providers (launch/diagnose section)", "source_changes": [], "uptime_at_completion": "~11 minutes", "warnings_this_run": ["warp::context_chips::current_prompt: GitDiffStats/KubernetesContext generator could not prepare execution context", "warp::ai::mcp::file_mcp_watcher: Failed to normalize Codex TOML: TOML parse error at ~/.codex/config.toml line 52", "warp::settings::cloud_preferences_syncer: Unable to create cloud preferences due to u
