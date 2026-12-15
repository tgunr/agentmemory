---
type: CommandRun
title: Inspect Hermes Desktop build log and config
description: Checking build status and YAML exclusion patterns
resource: agentmemory://observation/obs_mxnm2qy0_c3b36c1ad451
tags: ["ad-hoc signing", "build exclusion patterns", "macOS desktop packaging", "mixed sys.modules", "commandrun"]
timestamp: 2026-12-14T18:33:49.032378+00:00
source: agentmemory
session_id: local-06fdd89d78b159caa562d2f3b85e0cd3621571e4b78fcccdd1cbe6157499a016
importance: 4
confidence: 1
---
# Summary

The command inspected the recent Hermes desktop build log and the first 80 lines of the builder configuration. The build was successful using ad-hoc signing, though a warning about potential stale gateway modules was noted.

## Facts
- Desktop packaged app successfully built at /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes
- Build used ad-hoc signing because no Developer ID was configured
- A warning indicates previous code updates might require a gateway restart to avoid mixed sys.modules
- builder-debug.yml contains specific file exclusion patterns for the arm64 build

## Concepts
- ad-hoc signing
- build exclusion patterns
- macOS desktop packaging
- mixed sys.modules

## Files
- `/tmp/hermes-desktop-build.log`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/builder-debug.yml`

_Importance: 4 · Confidence: 1_
