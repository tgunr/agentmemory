---
type: discovery
title: Explore project documentation and development workflows
description: Reading AGENTS.md and CONTRIBUTING.md for project guidelines
resource: agentmemory://observation/obs_mxoogyrc_c3b2f66de2af
tags: ["Rust development workflow", "Automated PR review (Oz)", "CI/CD automation", "TUI/GUI architecture", "discovery"]
timestamp: 2026-12-15T12:28:37.752577+00:00
source: agentmemory
session_id: local-ace358094bb9d15b629589b369ccdc8f914f6d692b44d114089f490b1c6891ff
importance: 4
confidence: 1
---
# Summary

The agent examined the project's internal documentation to understand how to build, run, test, and contribute to the OpenWarp repository. This provides the necessary context for local development environment setup and the automated PR review process.

## Facts
- Main build commands: `cargo run` / `./script/run` (GUI) and `./script/run-tui` (TUI).
- Local server connection requires `WITH_LOCAL_SERVER=1` environment variable.
- Testing is managed via `cargo nextest`.
- Linting/Formatting via `./script/format` and `./script/presubmit`.
- PR review workflow: Oz (automated) review first, followed by Warp team human review.
- PRs with requested changes are automatically closed after 14 days of inactivity unless the `no-autoclose` label is applied.

## Concepts
- Rust development workflow
- Automated PR review (Oz)
- CI/CD automation
- TUI/GUI architecture

## Files
- `AGENTS.md`
- `CONTRIBUTING.md`

_Importance: 4 · Confidence: 1_
