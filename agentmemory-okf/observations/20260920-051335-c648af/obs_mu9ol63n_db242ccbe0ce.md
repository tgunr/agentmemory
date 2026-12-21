---
type: discovery
title: Listed 15 software-development skills
description: Available skills catalog for the software-development category
resource: agentmemory://observation/obs_mu9ol63n_db242ccbe0ce
tags: ["git auto-commit watcher", "git recovery", "git workflows", "GitHub CLI", "Hermes Desktop Electron app", "Hermes TUI", "OKF AgentMemory index", "OpenSCAD", "discovery"]
timestamp: 2026-09-20T10:36:14.242222+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 2
confidence: 1
---
# Summary

A skills list returned 15 software-development skills covering Git automation, recovery, and workflows; GitHub CLI; Hermes desktop and UI tooling; OKF AgentMemory indexing; OpenSCAD work on Samba mounts; planning; service debugging; software methodology; systematic debugging; V compiler builds on network mounts; and Xcode agent integration. This catalog helps route future tasks to the correct specialized skill.

## Facts
- The software-development category contains 15 skills.
- git-auto-commit-watcher watches git repositories, debounces modified tracked files into one AI-generated commit per repo using hermes --cli -z, notifies macOS for new untracked files for manual review, runs optional pre-flight checks such as zsh -n and python3 -m py_compile that abort commits, handles submodules by auto-committing pointer changes and skipping dirty content with a persistent skip-set, and runs as a launchd agent.
- git-recovery diagnoses and recovers lost code changes in git, including silent merge drops, orphaned commits, and missing code after upstream merges.
- git-workflows is for merging branches and resolving Git conflicts.
- github provides GitHub access via the gh CLI for PRs, issues, reviews, repos, and auth.
- hermes-desktop covers building, repacking, debugging, and shipping fixes to the Hermes Desktop Electron app in apps/desktop, including desktop UI bugs such as sidebar duplicates, zoom, and project tree, renderer builds, live gateway introspection, the asar repack ship path, and the WebSocket gateway-probe technique.
- hermes-ui is for adding UI or readouts to Hermes desktop/TUI.
- okf-agentmemory-index unifies Hermes and Kilo history into AgentMemory via OKF index.
- openscad-cad is for editing and verifying OpenSCAD on a Samba mount.
- openscad-printable is for reverse-engineering STL files or generating printable OpenSCAD parts.
- plan writes a markdown plan to .hermes/plans/ without execution.
- service-debugging helps debug local daemons with selective endpoint failures.
- software-methodology covers TDD test-first, code review workflow, code simplification, throwaway spikes and experiments, and codebase inspection or LOC analysis.
- systematic-debugging is a 4-phase root cause debugging approach that emphasizes understanding bugs before fixing.
- v-compiler-build builds the V language compiler from vlang/v source, especially on macOS where the checkout may be on an SMB/NFS network mount, and covers the gmake Permission denied bootstrap trap plus the correct make invocation.
- xcode-agents connects external AI coding agents including Kilo, Claude, Codex, and Gemini to Xcode 27 either through the in-IDE ACP Add Agent flow under Settings to Intelligence to Agents or as an external MCP client via xcrun mcpbridge; it includes agent config store location, Kilo-specific gotchas such as acp argument, KILO_API_KEY versus KILOCODE_API_KEY, and ACP not reusing OAuth, notes authMethods kilo-login as a red herring, mentions a post-restart panel-picker requirement, and explains how to diagnose the Get Codex to start conversation fallback.

## Concepts
- git auto-commit watcher
- git recovery
- git workflows
- GitHub CLI
- Hermes Desktop Electron app
- Hermes TUI
- OKF AgentMemory index
- OpenSCAD
- Samba mount
- TDD
- systematic debugging
- V language compiler build
- SMB/NFS network mount
- Xcode ACP agent integration
- xcrun mcpbridge

_Importance: 2 · Confidence: 1_
