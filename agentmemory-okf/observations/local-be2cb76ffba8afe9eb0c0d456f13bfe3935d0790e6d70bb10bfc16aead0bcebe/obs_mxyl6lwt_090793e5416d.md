---
type: CommandRun
title: Inspected profile env resolution and launch-home routing
description: Grep of hermes_cli/profiles.py and terminal_backends/local.py for profile env helpers
resource: agentmemory://observation/obs_mxyl6lwt_090793e5416d
tags: ["profile environment resolution", "HERMES_HOME routing", "launch profile env stripping", "terminal backend child environment", "junction symlink aliases", "commandrun"]
timestamp: 2026-12-22T10:54:17.453281+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

An inspection of profile-environment helpers clarified how Hermes resolves profile homes and prevents launch-profile settings from leaking into routed child terminals. This matters for consistent env behavior between standalone profile invocations and served profiles.

## Facts
- resolve_profile_env in hermes_cli/profiles.py:2318 maps a profile name to a HERMES_HOME path; when HERMES_HOME is already set it preserves the configured spelling (junction/symlink alias) to keep launcher lexical provenance per issue #82581.
- _is_routed_home in terminal_backends/local.py:666 returns True when target_home is not the process's own launch home, using is_process_home.
- strip_launch_profile_env in terminal_backends/local.py:675 removes launch-profile residue such as HERMES_MODEL, TERMINAL_ENV, and HERMES_LANGUAGE from a child env built for another served profile; target_home defaults to the active home override and is a no-op when no target exists or target equals the launch profile.

## Concepts
- profile environment resolution
- HERMES_HOME routing
- launch profile env stripping
- terminal backend child environment
- junction symlink aliases

## Files
- `hermes_cli/profiles.py`
- `terminal_backends/local.py`

_Importance: 4 · Confidence: 1_
