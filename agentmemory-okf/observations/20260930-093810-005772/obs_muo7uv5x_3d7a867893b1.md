---
type: FileRead
title: Desktop i18n key extractor for language-pack validation
description: Node script that derives and checks the Desktop translation key catalog from src/i18n/en.ts
resource: agentmemory://observation/obs_muo7uv5x_3d7a867893b1
tags: ["i18n key extraction", "language-pack validation", "esbuild bundling", "JSON key catalog", "drift check", "Node CLI script", "flattenMessageKeys", "fileread"]
timestamp: 2026-09-30T14:44:25.793889+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 6
confidence: 1
---
# Summary

The file is a Node CLI helper that keeps the Desktop translation key catalog in sync with the English source. It bundles the TypeScript i18n module, flattens all message leaves, and can either regenerate or verify the committed JSON catalog. This matters because language-pack validation depends on an exact, committed key list that the app build must not modify.

## Facts
- The script exports SURFACE as 'desktop' and emits the key set used by hermes plugins validate to compare a language pack's lang.desktop.yaml keys against locales/_keys.desktop.json.
- It derives locales/_keys.desktop.json from src/i18n/en.ts by collecting every leaf dotted path, recursively flattening records, and sorting the keys; function-valued entries are treated as keys because packs can override them with positional strings such as {0} or {1}.
- flattenKeys mirrors flattenMessageKeys in apps/shared and returns sorted leaf paths, supporting an optional prefix for nested paths.
- loadEnglishCatalog bundles apps/desktop/src/i18n/en.ts with esbuild into a temporary ESM file under apps/desktop/build/i18n-keys, importing it in Node and removing the temp file afterward.
- The esbuild build targets node22, uses JSX automatic, bundles dependencies, and aliases @hermes/shared subpaths plus @ to apps/desktop/src; CSS, SVG, PNG, and WOFF2 loaders are set to empty because styles and assets do not affect the catalog shape.
- emitDesktopKeys resolves source and output paths, defaults output to locales/_keys.desktop.json, and with check compares rendered output to the existing file; mismatch or missing file throws an error instructing the user to run npm run i18n:keys in apps/desktop and commit the result.
- The build never writes the key file because a dirty checkout would break hermes update, so the script is run via npm run i18n:keys and the committed result is verified with --check.

## Concepts
- i18n key extraction
- language-pack validation
- esbuild bundling
- JSON key catalog
- drift check
- Node CLI script
- flattenMessageKeys

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/scripts/i18n-keys.mjs`

_Importance: 6 · Confidence: 1_
