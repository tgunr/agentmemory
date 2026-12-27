---
type: CommandRun
title: Read apply_classify.py main() CLI entrypoint lines 205-240
description: sed inspection of the /classify MCP toggle script; read-only, exit code 0
resource: agentmemory://observation/obs_muqmhzvc_e9ab787b87fd
tags: ["Python argparse CLI", "MCP server toggle", "config.yaml profile resolution", "dry-run vs apply", "commandrun"]
timestamp: 2026-10-02T07:09:51.958312+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 2
confidence: 1
---
# Summary

Inspected the CLI entrypoint of apply_classify.py to understand how MCP server toggles are applied. The tool confirmed argument semantics and the default dry-run behavior, no file was modified. Useful for knowing how to safely toggle /classify servers.

## Facts
- Command used sed -n '205,240p' on apply_classify.py with S=/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts
- Script defines main(argv=None) with argparse options: --enable (nargs='*', metavar SERVER, sets enabled=true for listed servers and false for others; nothing passed disables all), --config (explicit config.yaml path overriding profile resolution), --dry-run, and --apply (write config.yaml)
- When --config is given, it reassigns global CONFIG_PATH via resolve_config_path(args.config)
- Behavior is dry by default: dry = args.dry_run or not args.apply, then calls apply(set(args.enable), dry_run=dry)
- Script ends with if __name__ == '__main__': raise SystemExit(main())

## Concepts
- Python argparse CLI
- MCP server toggle
- config.yaml profile resolution
- dry-run vs apply

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 2 · Confidence: 1_
