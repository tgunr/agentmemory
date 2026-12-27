---
type: CommandRun
title: Hermes project DB migration failed on open_db() signature
description: Attempting to register /Users/davec/projects/Develop and six subfolders in the Hermes CLI projects database.
resource: agentmemory://observation/obs_mupx7r8v_2b07854bd068
tags: ["Hermes CLI projects_db", "SQLite database access", "Python execute_code", "project folder migration", "open_db path argument", "commandrun"]
timestamp: 2026-10-01T19:22:03.820000+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 3
confidence: 1
---
# Summary

The script tried to migrate six development projects under /Users/davec/projects/Develop into a new Hermes CLI project named Develop. It stopped immediately because pdb.open_db() requires a path argument, so the migration did not run.

## Facts
- The execute_code Python script inserted /Users/davec/.hermes/hermes-agent into sys.path and imported hermes_cli.projects_db as pdb.
- It called pdb.open_db() without the required path argument, causing TypeError: open_db() missing 1 required positional argument: 'path'.
- Intended project was name Develop, slug develop, primary_path /Users/davec/projects/Develop, with description "Development work migrated from the retired 'develop' profile (2026-10-01)."
- Intended subfolders were /Users/davec/projects/Develop/VoidBreath, /Users/davec/projects/Develop/Factor, /Users/davec/projects/Develop/TiltPal, /Users/davec/projects/Develop/V, /Users/davec/projects/Develop/CameraGrid, and /Users/davec/projects/Develop/Leveler with matching labels VoidBreath, Factor, TiltPal, V, CameraGrid, and Leveler.
- Execution failed before project lookup/creation or folder additions; exit_code was 1 and stdout was empty, so no database changes were reported.

## Concepts
- Hermes CLI projects_db
- SQLite database access
- Python execute_code
- project folder migration
- open_db path argument

## Files
- `/Users/davec/projects/Develop`
- `/Users/davec/projects/Develop/VoidBreath`
- `/Users/davec/projects/Develop/Factor`
- `/Users/davec/projects/Develop/TiltPal`
- `/Users/davec/projects/Develop/V`
- `/Users/davec/projects/Develop/CameraGrid`
- `/Users/davec/projects/Develop/Leveler`

_Importance: 3 · Confidence: 1_
