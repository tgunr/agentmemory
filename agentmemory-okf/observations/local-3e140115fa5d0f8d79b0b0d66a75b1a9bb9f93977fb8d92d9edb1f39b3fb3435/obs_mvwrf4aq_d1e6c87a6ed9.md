---
type: discovery
title: Profiles router uses profiles_to_serve for target enumeration
description: Inspecting profile targeting helpers in web_routers/profiles.py and profiles.py home resolution
resource: agentmemory://observation/obs_mvwrf4aq_d1e6c87a6ed9
tags: ["profile enumeration", "profiles_to_serve vs list_profiles", "sidebar fan-out polling", "scoped profile reads", "default profile fallback", "pinned row pagination", "HERMES_HOME resolution", "discovery"]
timestamp: 2026-10-31T18:53:55.198734+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 5
confidence: 1
---
# Summary

The agent grepped the profiles web router and core profiles module to understand how per-profile home directories are enumerated for polled sidebar fan-out calls. The key finding is that `_profile_targets` deliberately avoids the heavier `list_profiles` in favor of the pure directory read `profiles_to_serve`, with a "default"-only fallback on failure, and that scoped reads let the Desktop build an all-profiles view from per-profile grants. Supporting helpers handle row tagging (profile name, default flag, 300s active heuristic, boolean coercion) and pinned-row back-fill semantics.

## Facts
- Profiles.py line 221 defines `_profile_targets(log_label: str) -> list[tuple[str, Path]]`, returning (name, home) for every profile with a fallback to `default` alone.
- `_profile_targets` uses `profiles_mod.profiles_to_serve(multiplex=True, include_standalone=True, include_parked=True)` instead of `list_profiles`, because it is a pure directory read; `list_profiles` parses config/meta and probes gateways per profile (issue #114041).
- Enumeration failures are caught broadly and logged via `_log.exception("%s: profile enumeration failed", log_label)`, yielding an empty list that then falls back to `("default", profiles_mod.get_profile_dir("default"))`.
- `_scoped_profile_targets(log_label, profile)` (line 237) filters targets by profile name; scope defaults to "all", and the docstring notes a native grant may read only the profile it names so Desktop assembles the all-profiles view from one scoped read per profile.
- `_tag_rows` (line 245) stamps session rows with `profile`, `is_default_profile` (name == "default"), `is_active` (ended_at is None and now - last_active/started_at < 300s heuristic), and coerces `archived`/`pinned` from SQLite 0/1 to booleans.
- `_pinned_window(rows, offset, cap)` (line 259) returns rows[offset:offset+cap] plus all pinned rows beyond it because per-profile queries back-fill pinned rows past LIMIT.
- In hermes_cli/profiles.py: `_RESERVED_NAMES = frozenset({"hermes", "default", "test", "tmp", "root", "sudo"})` (line 276); `list_profiles` is at line 984 and appends `_profile_info("default", default_home, is_default=True, ...)` (line 993).
- Many canonicalization branches special-case "default" (lines 390-391, 403, 441, 460, 1366, 1707, 1964); `profiles_to_serve` builds `serve: list[tuple[str, Path]] = [("default", default)]` at line 1106; profile name inference from HERMES_HOME returns "default" when unset or ~/.hermes (line 1981).

## Concepts
- profile enumeration
- profiles_to_serve vs list_profiles
- sidebar fan-out polling
- scoped profile reads
- default profile fallback
- pinned row pagination
- HERMES_HOME resolution

## Files
- `~/.hermes/hermes-agent/hermes_cli/web_routers/profiles.py`
- `~/.hermes/hermes-agent/hermes_cli/profiles.py`

_Importance: 5 · Confidence: 1_
