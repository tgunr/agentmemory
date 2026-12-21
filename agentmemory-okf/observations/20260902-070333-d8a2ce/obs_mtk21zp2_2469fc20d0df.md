---
type: Search
title: Listed software-development skills (16+ returned, output truncated)
description: skills_list query for category "software-development" succeeded
resource: agentmemory://observation/obs_mtk21zp2_2469fc20d0df
tags: ["skills registry", "software development workflow", "macOS native build", "SMB-mounted source tree", "Swift 6 strict concurrency", "Electron app repackaging", "git auto-commit watcher", "systematic debugging", "search"]
timestamp: 2026-09-02T12:11:13.522379+00:00
source: agentmemory
session_id: 20260902_070333_d8a2ce
importance: 2
confidence: 1
---
# Summary

Queried the skill registry for the software-development category and received a successful list of available skills, truncated mid-entry. The skills cover git automation/recovery, Hermes desktop (Electron) debugging and DOM inspection, macOS native/Swift/V-compiler builds (notably SMB-mounted-source workarounds), OpenSCAD CAD work, and generic methodology/debugging workflows. This inventory is useful for selecting the right skill before starting a development task.

## Facts
- skills_list with category "software-development" returned success=true and at least 16 skills (response truncated mid-entry for xcode-agents).
- git-auto-commit-watcher: watches git repos and auto-commits tracked changes with AI-generated messages via `hermes --cli -z`; debounces per repo, notifies on untracked files, supports pre-flight checks (zsh -n, python3 -m py_compile), handles submodules with a persistent skip-set, runs as a launchd agent.
- git-recovery: diagnose/recover lost changes — silent merge drops, orphaned commits, missing code after upstream merges.
- hermes-desktop: build, repack, debug and ship fixes to the Electron app in apps/desktop; covers the asar repack ship path and WebSocket gateway-probe technique.
- inspecting-hermes-desktop-dom: read live Hermes desktop DOM/CSS over CDP.
- macos-native-build: build native C/C++/V/Rust/Go projects on macOS, including SMB volume /Volumes/alpha and the Homebrew-gmake-on-smbfs "Permission denied" bootstrap trap.
- v-compiler-build: build vlang/v compiler from source on macOS with SMB/NFS mounts; gmake bootstrap trap and correct make invocation.
- swift-ios-build: build/verify Swift/SwiftUI iOS apps; SwiftPM packages, Swift 6 strict-concurrency pitfalls, xcodebuild with local derivedDataPath for Samba-mounted sources, CoreMotion data races, @Observable/@Bindable, SwiftUI Layout name clash, initializer-label mismatch.
- openscad-cad: editing/verifying OpenSCAD on a Samba mount; openscad-printable: reverse-engineer STL or generate printable OpenSCAD parts.
- Other skills listed: okf-agentmemory-index (unify Hermes+Kilo history into AgentMemory via OKF index), plan (write markdown plan to .hermes/plans/, no execution), service-debugging (local daemons with selective endpoint failures), software-methodology (TDD, code review workflow, simplification, spikes, codebase inspection/LOC analysis), systematic-debugging (4-phase root cause debugging), xcode-agents (connect Kilo/Claude/Codex/Gemini to Xcode 27 via ACP "Add Agent" or external MCP client via `xcrun mcpbridge`).

## Concepts
- skills registry
- software development workflow
- macOS native build
- SMB-mounted source tree
- Swift 6 strict concurrency
- Electron app repackaging
- git auto-commit watcher
- systematic debugging
- test-driven development

## Files
- `apps/desktop`
- `.hermes/plans/`
- `/Volumes/alpha`

_Importance: 2 · Confidence: 1_
