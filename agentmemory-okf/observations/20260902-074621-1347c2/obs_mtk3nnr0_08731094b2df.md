---
type: discovery
title: Software-development skills inventory
description: Available reusable skills for coding-agent workflows on macOS and Hermes
resource: agentmemory://observation/obs_mtk3nnr0_08731094b2df
tags: ["git automation", "git recovery", "GitHub CLI", "Electron desktop app", "Chrome DevTools Protocol", "macOS native build", "SMB mount build pitfalls", "OKF AgentMemory index", "discovery"]
timestamp: 2026-09-02T12:56:04.089575+00:00
source: agentmemory
session_id: 20260902_074621_1347c2
importance: 3
confidence: 1
---
# Summary

The agent requested the software-development skill catalog and received a broad set of reusable workflows for git automation and recovery, GitHub operations, Hermes desktop debugging and building, macOS native and language compiler builds, iOS Swift builds, OpenSCAD, planning, service debugging, and methodology. These skills encode environment-specific traps, especially SMB/Samba mount build failures and Swift 6 concurrency issues, so loading the relevant skill is preferable to improvising. The listing was truncated after xcode-agents, so later software-development skills are not represented.

## Facts
- The software-development skill catalog includes git-auto-commit-watcher, which watches git repositories and debounces modified tracked files into one AI-generated commit per repo using hermes --cli -z.
- git-auto-commit-watcher sends macOS notifications and queues untracked files for manual review, runs optional pre-flight shell checks such as zsh -n and python3 -m py_compile that abort commits for staged failures, handles submodule pointer commits, skips dirty submodule content with a persistent skip-set, and runs as a launchd agent.
- git-recovery diagnoses lost code changes including silent merge drops, orphaned commits, and missing code after upstream merges.
- github provides GitHub operations via the gh CLI for PRs, issues, reviews, repos, and auth.
- hermes-desktop covers building, repacking, debugging, and shipping the Hermes Desktop Electron app in apps/desktop, including desktop UI issues such as sidebar duplicates, zoom, and project tree, renderer builds, the live gateway, the asar repack ship path, and WebSocket gateway probing.
- inspecting-hermes-desktop-dom reads the live Hermes desktop DOM and CSS over CDP.
- macos-native-build covers native C/C++/V/Rust/Go builds on macOS, especially sources on SMB volumes under /Volumes/alpha, and documents the Homebrew-gmake-on-smbfs Permission denied bootstrap trap and the correct invocation.
- okf-agentmemory-index unifies Hermes and Kilo history into AgentMemory via an OKF index.
- openscad-cad covers editing and verifying OpenSCAD on a Samba mount; openscad-printable covers reverse-engineering STL or generating printable OpenSCAD parts.
- plan writes a markdown plan to .hermes/plans/ without execution; service-debugging helps debug local daemons with selective endpoint failures.
- software-methodology covers TDD test-first workflows, code review, code simplification, throwaway spikes and experiments, and codebase inspection or LOC analysis.
- swift-ios-build covers building and verifying iOS Swift/SwiftUI apps on macOS, SwiftPM app packages, Swift 6 strict-concurrency pitfalls with the simulator SDK, xcodebuild on Samba-mounted source requiring a local derivedDataPath, and common errors including CoreMotion data races, @Observable/@Bindable, a SwiftUI Layout name clash, and initializer-label mismatches.
- systematic-debugging provides a 4-phase root cause debugging approach that understands bugs before fixing them.
- v-compiler-build covers building the V language compiler vlang/v from source on macOS, especially SMB/NFS-mounted checkouts, and the gmake Permission denied bootstrap trap with the correct make invocation.
- xcode-agents covers connecting external AI coding agents such as Kilo, Claude, Codex, and Gemini to Xcode 27, including the ACP Add Agent flow; the skill listing was truncated after this entry.

## Concepts
- git automation
- git recovery
- GitHub CLI
- Electron desktop app
- Chrome DevTools Protocol
- macOS native build
- SMB mount build pitfalls
- OKF AgentMemory index
- OpenSCAD
- Swift iOS build
- Swift 6 concurrency
- V compiler build
- Xcode agents
- systematic debugging

_Importance: 3 · Confidence: 1_
