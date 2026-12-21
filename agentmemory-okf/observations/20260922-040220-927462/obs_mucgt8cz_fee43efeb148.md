---
type: discovery
title: Software development skills catalog (15)
description: skills_list for category software-development returned available skills and a hint to use skill_view(name).
resource: agentmemory://observation/obs_mucgt8cz_fee43efeb148
tags: ["skills catalog", "git automation", "git recovery", "GitHub CLI", "Electron desktop app", "OpenSCAD CAD", "planning", "systematic debugging", "discovery"]
timestamp: 2026-09-22T09:21:51.966299+00:00
source: agentmemory
session_id: 20260922_040220_927462
importance: 3
confidence: 1
---
# Summary

The agent enumerated available software-development skills. The catalog spans Git automation and recovery, GitHub CLI use, Hermes desktop and UI tooling, OpenSCAD, planning, debugging methodology, V compiler builds on macOS network mounts, and Xcode agent integration. Full details, tags, and linked files require skill_view(name) per the tool hint.

## Facts
- Tool returned success true and count 15 for category software-development.
- git-auto-commit-watcher watches git repositories, debounces modified tracked files into one AI-generated commit per repo via hermes --cli -z, sends macOS notifications and queues new untracked files for manual review, runs optional pre-flight checks such as zsh -n and python3 -m py_compile that abort commits when staged files fail, handles submodules by auto-committing pointer changes and skipping dirty content with a persistent skip-set, and runs as a launchd agent for auto-start.
- git-recovery diagnoses and recovers lost code changes in git, including silent merge drops, orphaned commits, and missing code after upstream merges.
- git-workflows is used when merging branches or resolving Git conflicts.
- github provides GitHub access via gh CLI for PRs, issues, reviews, repos, and auth.
- hermes-desktop covers building, repacking, debugging, and shipping fixes to the Hermes Desktop Electron app in apps/desktop, including desktop UI bugs such as sidebar duplicates, zoom, and project tree, renderer builds, live gateway introspection, the asar repack ship path, and the WebSocket gateway-probe technique.
- hermes-ui is used when adding UI or readouts to Hermes desktop or TUI.
- okf-agentmemory-index unifies Hermes and Kilo history into AgentMemory via an OKF index.
- openscad-cad is used when editing or verifying OpenSCAD on a Samba mount.
- openscad-printable reverse-engineers STL or generates printable OpenSCAD parts.
- plan writes a markdown plan to .hermes/plans/ and does no execution.
- service-debugging helps debug local daemons with selective endpoint failures.
- software-methodology covers TDD test-first, code review workflow, code simplification, throwaway spikes and experiments, and codebase inspection or LOC analysis.
- systematic-debugging is a 4-phase root cause debugging method that understands bugs before fixing them.
- v-compiler-build builds the V language compiler vlang/v from source, especially on macOS where the checkout lives on an SMB or NFS network mount, and covers the gmake Permission denied bootstrap trap and the correct make invocation.
- xcode-agents connects external AI coding agents such as Kilo, Claude, Codex, and Gemini to Xcode 27 via the in-IDE ACP Add Agent flow under Settings to Intelligence to Agents or as an external MCP client using xcrun mcpbridge, including agent config store location, Kilo-specific gotchas such as acp arg, KILO_API_KEY versus KILOCODE_API_KEY, ACP not reusing OAuth, the authMethods kilo-login red herring, the post-restart panel-picker requirement, and diagnosing the Get Codex to start conversation fallback.

## Concepts
- skills catalog
- git automation
- git recovery
- GitHub CLI
- Electron desktop app
- OpenSCAD CAD
- planning
- systematic debugging
- V compiler build
- Xcode agent integration
- ACP MCP
- Hermes

_Importance: 3 · Confidence: 1_
