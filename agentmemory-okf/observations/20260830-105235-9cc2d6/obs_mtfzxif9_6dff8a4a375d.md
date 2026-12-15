---
type: FileRead
title: Read profiles.py implementation
description: Inspecting profile management and export logic
resource: agentmemory://observation/obs_mtfzxif9_6dff8a4a375d
tags: ["profile management", "atomic write", "environment variable inference", "file export filtering", "fileread"]
timestamp: 2026-08-30T16:00:40.576656+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

The user examined the implementation of profile management in profiles.py. This includes how active profiles are stored, how they are inferred from environment variables, and how profile exports are filtered to prevent accidental inclusion of sensitive or irrelevant files.

## Facts
- get_active_profile() reads the sticky profile name from ~/.hermes/active_profile, defaulting to "default".
- set_active_profile(name) performs atomic writes using a .tmp file and handles profile validation/existence checks.
- get_active_profile_name() infers the profile based on the HERMES_HOME environment variable path.
- _default_export_ignore implements a two-tier filtering system (root-level allow-list and universal exclusions) to safely export profiles.

## Concepts
- profile management
- atomic write
- environment variable inference
- file export filtering

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/profiles.py`

_Importance: 5 · Confidence: 1_
