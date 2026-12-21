---
type: discovery
title: Listed 15 available software-development skills
description: skills_list(category="software-development") returned a skill registry with 15 entries
resource: agentmemory://observation/obs_muci9ki9_b15435a9538f
tags: ["skill registry", "software-development", "git auto-commit", "Hermes Desktop Electron", "V language compiler build", "Xcode MCP/ACP agent integration", "OpenSCAD", "systematic debugging", "discovery"]
timestamp: 2026-09-22T10:02:33.871400+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

The agent enumerated the software-development skill category and received 15 skill entries. This establishes available tooling for git automation, Hermes desktop/UI work, OpenSCAD, V compiler builds, Xcode agent integration, and debugging/methodology, which can guide subsequent task selection.

## Facts
- skills_list succeeded with success=true, category="software-development", count=15.
- Available skills: git-auto-commit-watcher, git-recovery, git-workflows, github, hermes-desktop, hermes-ui, okf-agentmemory-index, openscad-cad, openscad-printable, plan, service-debugging, software-methodology, systematic-debugging, v-compiler-build, xcode-agents.
- git-auto-commit-watcher watches git repos and auto-commits debounced changes using hermes --cli -z, notifies/manual-reviews new untracked files, runs pre-flight shell checks (zsh -n, python3 -m py_compile), handles submodules (pointer changes auto-committed, dirty content skipped via persistent skip-set), and runs as a launchd agent.
- hermes-desktop covers building/repacking/debugging the Hermes Desktop Electron app (apps/desktop), asar repack ship path, WebSocket gateway-probe technique, and desktop UI bugs (sidebar duplicates, zoom, project tree).
- v-compiler-build covers building the V language compiler (vlang/v) from source on macOS where checkout lives on SMB/NFS network mount, including the gmake "Permission denied" bootstrap trap and correct make invocation.
- xcode-agents covers connecting Kilo/Claude/Codex/Gemini to Xcode 27 via ACP "Add Agent" or xcrun mcpbridge, including config store location, KILO_API_KEY vs KILOCODE_API_KEY gotchas, and the authMethods:[kilo-login] red herring.
- Other skills: git-recovery (lost changes/orphaned commits), git-workflows (merging/conflicts), github (gh CLI PRs/issues/reviews), hermes-ui (UI/readouts for Hermes desktop/TUI), okf-agentmemory-index (Hermes+Kilo history into AgentMemory via OKF index), openscad-cad/openscad-printable (OpenSCAD on Samba mounts; STL/printable parts), plan (write markdown plan to .hermes/plans/, no execution), service-debugging (local daemons with selective endpoint failures), software-methodology (TDD, code review, simplification, spikes, LOC analysis), systematic-debugging (4-phase root cause).
- Hint: use skill_view(name) to see full content, tags, and linked files.

## Concepts
- skill registry
- software-development
- git auto-commit
- Hermes Desktop Electron
- V language compiler build
- Xcode MCP/ACP agent integration
- OpenSCAD
- systematic debugging

## Files
- `.hermes/plans/`

_Importance: 3 · Confidence: 1_
