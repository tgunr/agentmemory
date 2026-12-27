---
type: CommandRun
title: Read task specs for session context and project switching
description: Inspected four temporary task description files in /tmp
resource: agentmemory://observation/obs_muo23fad_2ba9349f16d2
tags: ["session state", "gateway API", "project switching", "bottom rail UI", "accessible popup", "automated testing", "commandrun"]
timestamp: 2026-09-30T12:03:07.426920+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

The terminal command dumped four temporary task files describing a coordinated feature: expose canonical gateway/profile/project context, render it in the bottom rail, add accessible project switching, and test the flow. These specs define integration, UX, and acceptance constraints needed before implementing or reviewing the feature.

## Facts
- Read /tmp/t_d7ec1037_body.txt, which defines the canonical source requirement for the active gateway, profile, and project and asks for a reusable data interface exposing those values to UI components and supporting project changes for the current profile.
- The session-context task requires preserving existing behavior when values are unavailable and handling loading and error states without crashing; acceptance includes UI reading all three values, a valid project selection updating canonical session/project state, and safe rejection of invalid or unavailable projects.
- Read /tmp/t_b5f9be1e_body.txt, which asks for bottom-rail presentation of gateway, profile, and project using the task 0 integration, with accessible labels or tooltips, responsiveness to state changes, existing navigation and styling conventions, preserved space for other controls, and sensible missing/loading placeholders.
- Bottom-rail acceptance requires all three values visibly shown for a normal session, updates when session context changes, and remains usable on narrow screens and for keyboard and screen-reader users.
- Read /tmp/t_39a7202a_body.txt, which asks for a project popup listing projects available to the active profile, support selecting another project, immediately update the active session project, refresh bottom-rail and project-dependent views, and include loading, empty, unavailable, and failure states.
- Project-switch requirements include preventing duplicate submissions, closing the popup accessibly after success, retaining the user on the current page when possible, and making errors recoverable; acceptance requires profile-specific populated choices, a valid selection changing the active project, UI reflection, and recoverable errors.
- Read /tmp/t_107d4634_body.txt, which asks for automated tests covering bottom-rail rendering, popup opening, loading profile-specific project choices, switching projects, and updating displayed context after a switch.
- Testing scope includes missing context, loading, empty project lists, failed project requests, and rejected selections; the task requires running the relevant existing test suite, fixing regressions, covering the main successful path end to end where supported, and ensuring all relevant checks pass.

## Concepts
- session state
- gateway API
- project switching
- bottom rail UI
- accessible popup
- automated testing

## Files
- `/tmp/t_d7ec1037_body.txt`
- `/tmp/t_b5f9be1e_body.txt`
- `/tmp/t_39a7202a_body.txt`
- `/tmp/t_107d4634_body.txt`

_Importance: 4 · Confidence: 1_
