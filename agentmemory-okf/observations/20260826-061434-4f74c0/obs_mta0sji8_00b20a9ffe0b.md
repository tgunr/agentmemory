---
type: FileRead
title: Editing ~/.hermes/config.yaml: CLI vs Python recipes
description: Hermes config layering reference covering file-tool guardrails, slash-key handling, MCP server config, and when changes apply
resource: agentmemory://observation/obs_mta0sji8_00b20a9ffe0b
tags: ["config.yaml editing", "hermes config CLI", "YAML parsing verification", "regex substitution with DOTALL", "slash keys in nested maps", "MCP servers configuration", "session reset and gateway restart", "fileread"]
timestamp: 2026-08-26T11:38:11.262274+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 6
confidence: 1
---
# Summary

A skill reference was loaded explaining how to edit the security-sensitive Hermes config.yaml programmatically because the built-in file tools block it. The document distinguishes scalar CLI sets from a Python regex workaround for dict keys containing slashes, and warns that the regex can over-match and must be verified by YAML parsing. It also notes the shift of MCP servers into config.yaml and the requirement to reset or restart the gateway for changes to take effect.

## Facts
- patch and write_file tools refuse config.yaml with the message: Agent cannot modify security-sensitive configuration. Edit directly or use 'hermes config'. All edits must run from the SSH/terminal backend, not file tools.
- For scalars, use `hermes config set providers.turboquant.api "http://127.0.0.1:8083/v1"`; a slash inside a VALUE is fine, and each command prints a checkmark confirmation. Re-run remaining keys if the chain exits non-zero, since the operations are idempotent.
- `hermes config set` mangles a slash inside a DICT KEY, so the only reliable fix is a terminal Python heredoc that rewrites the models: sub-tree up to the next top-level key (fallback_providers:) using a DOTALL non-greedy regex, with an assertion that exactly one replacement occurred.
- Target config path is /Users/davec/.hermes/config.yaml; the models key should be Qwen/Qwen2.5-Coder-14B with context_length 32768, and verification via yaml.safe_load must print models key OK: ['Qwen/Qwen2.5-Coder-14B'] | ctx: 32768.
- Regex caveat: the models:.*?(?=fallback_providers:) pattern can over-match if fallback_providers: appears earlier or the models block is nested differently, so always confirm with the YAML parse check and sed -n the region around lines ~105-122 to verify the turboquant: header is intact and fallback_providers: follows.
- MCP servers now live in config.yaml under mcp_servers (for example command uvx with args [mcp-server-foo]); the old MCP Router is retired and must not be referenced.
- Config changes take effect only on /reset (new session) or a gateway restart, not mid-conversation.

## Concepts
- config.yaml editing
- hermes config CLI
- YAML parsing verification
- regex substitution with DOTALL
- slash keys in nested maps
- MCP servers configuration
- session reset and gateway restart

## Files
- `/Users/davec/.hermes/skills/configuration/hermes-config-layering/references/editing-config-yaml.md`
- `/Users/davec/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
