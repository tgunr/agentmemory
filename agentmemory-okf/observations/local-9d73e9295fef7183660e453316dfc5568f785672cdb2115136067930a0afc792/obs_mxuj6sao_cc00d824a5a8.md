---
type: Search
title: Search secret backend definitions in amazon-access secrets.py
description: Pattern search for env/backend classes in the secrets module
resource: agentmemory://observation/obs_mxuj6sao_cc00d824a5a8
tags: ["secrets management", "OS keychain backend", "Protocol class", "subprocess runner abstraction", "macOS Keychain security CLI", "libsecret secret-tool", "密钥后端", "密钥管理", "search"]
timestamp: 2026-12-19T14:47:21.792158+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 3
confidence: 1
---
# Summary

The agent searched the amazon-access secrets module for environment-variable and backend class definitions to understand the secret storage architecture. Results confirm a pluggable SecretBackend protocol with macOS Keychain and Linux Secret Service implementations, both driven through a subprocess Runner abstraction, plus a namespaced KeychainSecretStore wrapper. Results were truncated, so remaining matches would need offset=50 or a narrower pattern.

## Facts
- Search pattern: environ|getenv|backend|class .*Backend|def default over secrets.py with context=3; 75 total matches, output truncated
- Exception hierarchy: SecretNotFound(SecretError) and BackendUnavailable(SecretError)
- Runner type alias Callable[[list[str], "str | None"], CommandResult]; default_runner wraps subprocess.run with capture_output, text=True, timeout=30
- SecretBackend is a @runtime_checkable Protocol requiring get(service, account) -> str | None
- Implementations: MacKeychainBackend using /usr/bin/security (macOS login keychain), LinuxSecretServiceBackend using secret-tool (libsecret/GNOME Keyring/KWallet)
- KeychainSecretStore provides typed, namespaced access, initialized with a backend and default service SERVICE; raises UnknownSecret for bad names
- Regex _DUMP_ACCT_RE parses 'acct' attribute blobs from keychain dump output

## Concepts
- secrets management
- OS keychain backend
- Protocol class
- subprocess runner abstraction
- macOS Keychain security CLI
- libsecret secret-tool
- 密钥后端
- 密钥管理

## Files
- `/home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access/src/amazon_access/secrets.py`

_Importance: 3 · Confidence: 1_
