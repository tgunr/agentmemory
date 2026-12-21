---
type: Search
title: Listed software-development skills
description: skills_list tool returned 7 skills in the software-development category
resource: agentmemory://observation/obs_mske0578_a66ea951cd77
tags: ["skills_list", "software development skills inventory", "skill registry", "search"]
timestamp: 2026-08-08T13:06:00.396093+00:00
source: agentmemory
session_id: 20260808_075315_ed73a0
importance: 3
confidence: 1
---
# Summary

The skills_list tool was invoked to enumerate available software-development skills. It returned 7 distinct capabilities spanning code recovery, GUI verification, Hermes DOM inspection, planning, methodology, systematic debugging, and iOS/watchOS Xcode builds, giving the agent an inventory of reusable capabilities.

## Facts
- Tool: skills_list with input category "software-development"
- Returned 7 skills: git-recovery, gui-verification, inspecting-hermes-desktop-dom, plan, software-methodology, systematic-debugging, xcode-ios-watchos-build
- git-recovery: diagnose and recover lost code changes (silent merge drops, orphaned commits, missing code after upstream merges)
- gui-verification: verify desktop GUI app launch, controls, and cleanup
- inspecting-hermes-desktop-dom: read live Hermes desktop DOM/CSS over CDP
- plan: write markdown plan to .hermes/plans/; no execution
- software-methodology: TDD, code review workflow, code simplification, throwaway spikes/experiments, codebase inspection/LOC analysis
- systematic-debugging: 4-phase root cause debugging; understand bugs before fixing
- xcode-ios-watchos-build: Xcode project generation and build for iOS/watchOS on macOS — xcodegen, xcodebuild, simulator selection, cross-platform SPM pitfalls
- Hint: use skill_view(name) to see full content, tags, and linked files

## Concepts
- skills_list
- software development skills inventory
- skill registry

## Files
- `.hermes/plans/`

_Importance: 3 · Confidence: 1_
