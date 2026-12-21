---
type: CommandRun
title: himalaya envelope list failed: backend feature unavailable
description: Diagnosing himalaya email envelope listing with --debug; command exits 0 due to piping to head
resource: agentmemory://observation/obs_mtehayez_4f881db0661c
tags: ["himalaya CLI mail client", "envelope list command", "backend configuration", "pimalaya-tui", "Rust crates", "commandrun"]
timestamp: 2026-08-29T14:31:28.953160+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_093007
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes with the himalaya CLI but failed because the backend feature/configuration for listing envelopes is not available or not configured. The error originates in pimalaya-tui 0.2.2 backend code, pointing to a backend configuration issue rather than a syntax problem. This suggests the mail backend needs to be configured or enabled before envelope listing works.

## Facts
- Command run: timeout 60 himalaya envelope list --page-size 10 --debug 2>&1 | head -80
- Log shows INFO himalaya::email::envelope::command::list executing list envelopes command, then error: cannot list envelopes: feature not available, or backend configuration for this functionality is not set
- Error location: /Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/pimalaya-tui-0.2.2/src/himalaya/backend.rs:513
- Hint in output: run with --trace to enable verbose logs with backtrace
- Reported exit_code was 0, likely masked by the pipe to head rather than the command actually succeeding

## Concepts
- himalaya CLI mail client
- envelope list command
- backend configuration
- pimalaya-tui
- Rust crates

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/pimalaya-tui-0.2.2/src/himalaya/backend.rs`

_Importance: 4 · Confidence: 1_
