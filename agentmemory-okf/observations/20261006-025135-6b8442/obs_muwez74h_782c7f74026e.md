---
type: file_edit
title: Patched audit_repo.py to treat empty argv[1] as current directory
description: skill_manage applied two patches to project-context skill
resource: agentmemory://observation/obs_muwez74h_782c7f74026e
tags: ["CLI argument handling", "quick_commands arg substitution", "Path.resolve and expanduser", "file_edit"]
timestamp: 2026-10-06T08:25:54.639374+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

The skill_manage tool patched scripts/audit_repo.py to fix argument handling: when quick_commands invokes the script with an empty "$1", the script now treats it as "audit current directory" rather than passing an empty string to Path(). Documentation was also updated to warn against using "${1:-$PWD}" in quick_commands because substitute_args does not apply shell defaults on empty args.

## Facts
- Modified main() in scripts/audit_repo.py so an empty argv[1] (from quick_commands "$1" with no user argument) is treated as cwd via Path(raw.strip() or ".").expanduser().resolve()
- Previous code used Path(sys.argv[1] if len(sys.argv) > 1 else ".").expanduser().resolve(), which would pass an empty string as the path
- Updated skill documentation explaining that quick_commands substitute_args leaves empty $1 unchanged, so plain "$1" must be used and the script handles empty as cwd
- Both patch operations succeeded; file_path for second patch was null (documentation-only change)

## Concepts
- CLI argument handling
- quick_commands arg substitution
- Path.resolve and expanduser

## Files
- `scripts/audit_repo.py`

_Importance: 5 · Confidence: 1_
