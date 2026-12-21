---
type: CommandRun
title: Read Kilo Desktop troubleshooting documentation
description: Fetched https://kilo.ai/docs/desktop/troubleshooting via browser_exec
resource: agentmemory://observation/obs_mvauozs6_c5cb76ebb5ae
tags: ["Kilo Desktop troubleshooting", "local server kilo serve", "Git integration", ".gitignore file search", "Conda environments", "commandrun"]
timestamp: 2026-10-16T10:54:38.881640+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 3
confidence: 1
---
# Summary

Retrieved the Kilo Desktop troubleshooting page to capture known issues and resolutions for the AI desktop application, covering local server startup, git integration, sign-in requirements, local models, and gitignored file access.

## Facts
- Kilo Desktop runs the agent through a local kilo serve process that starts on demand and must report healthy before accepting requests.
- Troubleshooting topics include: app can't reach agent, Changes tab/branch switcher unavailable, agent asks to sign in, local model not listed, agent can't find files in gitignored folders.
- Git integration requires system git on PATH; macOS may need sudo xcodebuild -license for Xcode license acceptance; bare or unsafe repos hide the branch switcher.
- Conda environments and notebooks require a Kilo account; Local models appear only after sign-in, Local Model Server enabled, and model imported.
- The agent skips .gitignored folders when searching but can still open/edit such files via the Files tab, @ mention, or direct path.
- Workspace used: /Users/davec/.hermes/cache/browser-use/workspace/20261016_052544_912a20

## Concepts
- Kilo Desktop troubleshooting
- local server kilo serve
- Git integration
- .gitignore file search
- Conda environments

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/20261016_052544_912a20`

_Importance: 3 · Confidence: 1_
