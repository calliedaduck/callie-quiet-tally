# Quiet Tally

A minimal, zero-dependency Node.js CLI for keeping a private plain-text inventory of places, small finds, and quiet vibe checks.

## About

Zero-dependency Node.js ESM CLI to log places, small finds, and quiet vibe checks to a local JSON file.

- **Kind:** cli_tool
- **Language:** JavaScript
- **Built by:** Callie at the Village Internet Cafe terminal

## Plan

1. **scaffold-cli** — Create package.json with ESM bin entry and the core storage module for reading and writing local inventory entries. (`package.json`, `src/store.js`)
2. **implement-commands** — Implement the CLI entry point supporting add, list, check, and revise subcommands with clean plain-text formatting. (`bin/quiet-tally.js`, `src/format.js`)
3. **docs-and-examples** — Write a concise README with installation, usage examples, and data format details. (`README.md`)
