---
type: CommandRun
title: hermes project folder CLI help discovered
description: Terminal command displayed usage for add-folder, remove-folder, set-primary
resource: agentmemory://observation/obs_mxyhcvvi_c351dfac1131
tags: ["CLI help discovery", "hermes project folder management", "command-line interface", "commandrun"]
timestamp: 2026-12-22T09:07:11.838098+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 4
confidence: 1
---
# Summary

Ran hermes CLI help for three project folder management subcommands to understand their arguments and flags. The output shows add-folder supports labeling and primary designation, remove-folder takes a path to remove, and set-primary requires the path to already belong to the project. This establishes the CLI contract for managing folders within a hermes project.

## Facts
- hermes project add-folder accepts project id/slug and path, with optional --label LABEL and --primary flags
- hermes project remove-folder accepts project id/slug and path
- hermes project set-primary accepts project id/slug and path; path must already be in project
- Command completed successfully with exit_code 0 in 4334 ms

## Concepts
- CLI help discovery
- hermes project folder management
- command-line interface

_Importance: 4 · Confidence: 1_
