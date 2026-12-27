---
type: FileRead
title: Profile identity and tombstone logic in hermes_constants.py
description: Read lines 301-377 of Hermes constants module
resource: agentmemory://observation/obs_mugbsews_bf9f130c9728
tags: ["named profile identity markers", "profile tombstone soft-delete", "servable identity vs empty .env shell", "perfil nomeado marcadores de identidad", "tumbaleza de perfil borrado suave", "fileread"]
timestamp: 2026-09-25T02:12:20.473545+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Read a section of hermes_constants.py defining named profile lifecycle functions. The code distinguishes between a profile having any identity marker, having a servable identity (excluding empty .env leftovers from crashed creates), and being live (not tombstoned). Deleted profiles are soft-deleted via tombstone files rather than immediate removal.

## Facts
- Path read: /Users/davec/.hermes/hermes-agent/hermes_constants.py
- _PROFILE_IDENTITY_MARKERS = ("config.yaml", ".env", "SOUL.md", "profile.yaml", "auth.json", "state.db")
- PROFILE_ID_RE = re.compile(r"^[a-z0-9][a-z0-9_-]{0,63}$")
- named_profile_has_identity checks markers via is_file() or is_symlink()
- named_profile_has_servable_identity excludes empty .env files but accepts symlinks and non-empty .env
- named_profile_is_live requires existing dir with identity and not tombstoned
- mark_named_profile_deleted writes "deleted\n" to a tombstone file under _DELETED_PROFILES_DIR
- clear_named_profile_deleted unlinks the tombstone with missing_ok=True
- assert_named_profile_home_live raises FileNotFoundError for missing or tombstoned profile homes

## Concepts
- named profile identity markers
- profile tombstone soft-delete
- servable identity vs empty .env shell
- perfil nomeado marcadores de identidad
- tumbaleza de perfil borrado suave

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`

_Importance: 5 · Confidence: 1_
