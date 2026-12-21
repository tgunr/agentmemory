---
type: CommandRun
title: Inspect git/cd logic in mirror-okf-remote.sh on pve.local
description: Grep for REPO=, cd, and git -C usage inside the hook script
resource: agentmemory://observation/obs_mutjyo4i_9c0f94bc03e7
tags: ["SSH remote command execution", "shell script inspection", "git submodule staging", "git -C with -c identity override", "pipeline exit code masking", "ai/agentmemory hooks", "commandrun"]
timestamp: 2026-10-04T08:22:09.566874+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20261004_030009
importance: 4
confidence: 1
---
# Summary

The agent SSHed into pve.local to inspect the mirror-okf-remote.sh hook script, grepping for REPO=, cd, and git -C to understand how it locates repos and commits. The grep revealed the script has no REPO= variable; it cd's into $OUT and performs submodule staging/committing against $PARENT for $SUB with the identity hermes@local / Hermes. Because the result was piped through head, the exit code is unreliable and would need a pipe-free re-run to confirm.

## Facts
- Command: ssh -o BatchMode=yes -o ConnectTimeout=15 pve.local "cd /beta/ai/agentmemory-hooks && grep -nE 'REPO=|cd |git -C' mirror-okf-remote.sh | head -8"
- Script path: /beta/ai/agentmemory-hooks/mirror-okf-remote.sh
- No REPO= assignment matched the grep; the script instead uses variables $OUT (bundle dir), $PARENT, and $SUB.
- Line 34: cd "$OUT" || { echo "BRIDGE_FAILED: cannot cd into bundle dir $OUT"; exit 1; }
- Line 52: checks submodule change via git -C "$PARENT" diff --submodule=log -- "$SUB".
- Line 53: git -C "$PARENT" add "$SUB"
- Line 54: commits from parent repo with inline identity: git -C "$PARENT" -c user.email="hermes@local" -c user.name="Hermes" ...
- Exit code reported 0, but it is the status of the piped head, not the ssh/grep; hook hints to re-run without pipe to confirm real status.

## Concepts
- SSH remote command execution
- shell script inspection
- git submodule staging
- git -C with -c identity override
- pipeline exit code masking
- ai/agentmemory hooks

## Files
- `/beta/ai/agentmemory-hooks/mirror-okf-remote.sh`

_Importance: 4 · Confidence: 1_
