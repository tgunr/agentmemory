---
type: FileRead
title: Read Hermes desktop skill: session/profile triage ladder
description: SKILL.md lines 200-280, debugging guidance for gateway/profile/session attribution in Hermes desktop
resource: agentmemory://observation/obs_mwuoyiir_9e2b85f40d38
tags: ["Hermes desktop debugging", "gateway version skew", "connection attribution scope", "profile scoping / isolated serve", "project tree synthetic Home bucket", "session list empty triage", "fileread"]
timestamp: 2026-11-24T12:49:11.235199+00:00
source: agentmemory
session_id: local-6553cd15b597e25d370561c35ed697087138345c4500b60b1cbc5906b34b6563
importance: 6
confidence: 1
---
# Summary

The agent read Hermes desktop skill documentation covering triage of empty session lists and duplicate sidebar project names. The key takeaway is to distinguish build/version skew, connection attribution scope, per-profile gating, and synthetic UI buckets before concluding data is missing, with a documented ladder per failure mode.

## Facts
- Recurring `client_upgrade_required` every few seconds in `~/.hermes/logs/desktop.log` indicates a pre-fence client: compare `~/.hermes/desktop-build-stamp.json` with the gateway host's `hermes --version`, then ship a matching build. This is not an enumeration bug — do not keep digging.
- The status-bar profile menu shows the active gateway's `profiles.list` plus fleet groups from other connections; an SSH connection reports `profiles: null` (connect-on-demand), so its agents appear only after the desktop dials it and its per-profile isolated backend answers.
- The project chip/tree reads `/api/profiles/projects/tree` (all profiles) only under "all profiles" scope; a profile-scoped window uses JSON-RPC `projects.tree`, which returns only that one profile's projects — often none.
- Session list empty for ONE gateway while the other shows rows is an attribution problem, not data: the renderer stamps every untagged row with the ambient `$apiRequestScope.connectionId` and groups rows per `[connectionId, profile]`, so a scope left on the other connection files rows under that gateway and leaves the "this device" section empty. Prove the backend returns rows with `scripts/probe_sidebar.sh` plus `sqlite3` counts, then have the user hit View → Reload (⌘R) — a stale ambient scope survives normal navigation but not a renderer reload.
- A reload is a test, not a cure: if reload AND full quit + relaunch still leave one profile's section empty while sibling profiles on the SAME gateway render rows, attribution is ruled out. Then suspect a per-profile gate (`filterSessionsByProfileScope` with a scope key not equal to the rows' `profile`) or query exclusions (`archived`/`hidden`). Do not re-offer reload advice; use the profile-specific ladder in `references/statusbar-profiles-projects.md` ("Branch: one PROFILE is empty while sibling profiles on the same gateway render"), which includes an in-process `TestClient` replay needing no session token, an unauthenticated `/api/health` commit check for a stale-code gateway, and an "All profiles" escape hatch that surfaces rows while the scoped path is broken.
- Two sidebar projects with the same name are usually one row plus the synthetic `Home` bucket, not two rows: `tui_gateway/project_tree.py` hardcodes `NO_PROJECT_ID = "__no_project__"` and `NO_PROJECT_LABEL = "Home"`, synthesizing that bucket from every session no project claimed; it has no `projects.db` row and can never be merged or deleted, so a real project named `Home` (natural for a `primary_path` of `$HOME`) just renders a second identical header. Rename the REAL project via `UPDATE projects SET name=...`, never `slug`.

## Concepts
- Hermes desktop debugging
- gateway version skew
- connection attribution scope
- profile scoping / isolated serve
- project tree synthetic Home bucket
- session list empty triage

## Files
- `/Users/davec/.hermes/skills/software-development/hermes-desktop/SKILL.md`
- `references/statusbar-profiles-projects.md`
- `scripts/probe_sidebar.sh`
- `tui_gateway/project_tree.py`

_Importance: 6 · Confidence: 1_
