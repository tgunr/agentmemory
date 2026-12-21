---
type: FileRead
title: Read lifecycle_guard.py gateway lifecycle command detection logic
description: Lines 380+ of the cron lifecycle guard covering profile identity and command-pattern scanning
resource: agentmemory://observation/obs_mx8zckey_345bb4767236
tags: ["gateway lifecycle guard", "launchctl/systemctl command blocking", "shell tokenization bypass (quote splicing)", "heredoc body masking", "self-targeting profile protection", "recursion-level safety choke point", "fileread"]
timestamp: 2026-12-04T12:48:49.498783+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 3
confidence: 1
---
# Summary

This read captured the core detection logic of the cron lifecycle guard, which blocks agents from running gateway lifecycle commands (launchctl/systemctl restarts) against themselves while permitting sibling-profile restarts. The code documents multiple layered bypass fixes: shell quote/backslash splicing of verbs, heredoc body masking, and code-consumer payloads. Understanding these functions matters because this file is the security boundary for self-targeting gateway restarts.

## Facts
- `_named_profile_is_current(named)` returns True only when the named profile matches `_current_profile_name()` (case-insensitive, stripped); with no profile identity nothing is blocked so sibling restarts stay allowed.
- `_contains_launchctl_gateway_lifecycle(normalized_text)` is an order-independent companion to "Branch B": requires both `_LAUNCHCTL_LIFECYCLE_VERBS_RE` and `_HERMES_GATEWAY_LABEL_RE` to match.
- `contains_gateway_lifecycle_command(text)` is the single choke point used by `_contains_unsafe_gateway_action` at every recursion level, so referenced-script and `sh -c` payload scanning inherit its fixes.
- Passes in order: raw-text regex (only pass that fires on input shlex cannot tokenize, e.g. Python source); profile-flag form; same regex on shell-tokenized segments with quotes/escapes resolved; order-independent launchctl pass.
- Tokenization closes quote-splicing bypasses like `kick"start"` and backslash-escaped `kick\\start` that resolve to `kickstart` in a real shell (#80269, reported against #80260's bootout parity fix).
- `_GATEWAY_LIFECYCLE_PATTERN` still requires a `hermes`/`gateway` token, keeping gateway-label anchoring.
- Inert heredoc bodies (quoted delimiter + data-sink consumer, e.g. `cat > f <<'EOF'`) are masked via `strip_inert_heredoc_bodies(text, mask_code_consumers=False)` before scanning (#88336); the stripper fails open on any ambiguity so executable heredocs are still scanned.
- `mask_code_consumers=False` keeps python/osascript bodies visible because their payload reaches a shell at runtime (`os.system`, `do shell script`) — hiding it would allow inline lifecycle commands to evade detection (#127698).

## Concepts
- gateway lifecycle guard
- launchctl/systemctl command blocking
- shell tokenization bypass (quote splicing)
- heredoc body masking
- self-targeting profile protection
- recursion-level safety choke point

## Files
- `/Users/davec/.hermes/hermes-agent/cron/lifecycle_guard.py`

_Importance: 3 · Confidence: 1_
