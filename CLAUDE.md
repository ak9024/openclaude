# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- Install deps: `bun install`
- Build CLI: `bun run build`
- Run built CLI: `node dist/cli.mjs`
- Run local dev loop: `bun run dev`
- Run provider-profile launch: `bun run dev:profile`
- Fast local preset: `bun run dev:fast`
- Coding-oriented local preset: `bun run dev:code`
- Full test suite: `bun test`
- Single test file: `bun test path/to/file.test.ts`
- Provider-focused tests: `bun run test:provider`
- Provider recommendation tests: `bun run test:provider-recommendation`
- Typecheck: `bun run typecheck`
- Smoke test built CLI: `bun run smoke`
- Coverage + HTML heatmap: `bun run test:coverage`
- Rebuild coverage UI only: `bun run test:coverage:ui`
- Runtime diagnostics: `bun run doctor:runtime`
- Runtime diagnostics JSON: `bun run doctor:runtime:json`
- Privacy verification: `bun run verify:privacy`
- Hardening checks: `bun run hardening:check`
- Strict hardening checks: `bun run hardening:strict`

### VS Code extension
From `vscode-extension/openclaude-vscode/`:
- Test: `npm run test`
- Lint: `npm run lint`
- Package: `npm run package`

## Architecture

- `bin/openclaude` is the launcher. It runs `dist/cli.mjs` when present and otherwise tells contributors to build first.
- `src/entrypoints/cli.tsx` is the bootstrap entrypoint. It handles fast paths like `--version`, applies provider/profile env setup, validates provider configuration, and only then loads the full CLI.
- `src/main.tsx` is the main CLI/TUI orchestrator. It initializes config, auth, MCP, plugins, skills, permissions, startup state, and renders the interactive app.
- `src/commands.ts` is the slash-command registry. It mixes built-in commands with bundled skills, plugin skills, workflow commands, and feature-gated/internal-only commands.
- `src/tools.ts` is the tool registry. It defines which tools are exposed, including file tools, Bash, agents, tasks, MCP resource tools, plan/worktree tools, and optional feature-gated tools.
- `src/query.ts` is the main agent loop. It manages message normalization, model querying, tool execution, auto-compact behavior, and continuation/recovery paths.
- Provider-profile support is centered on `src/utils/providerProfile.ts`. Workspace-local `.openclaude-profile.json` can override startup env for OpenAI-compatible, Ollama, Codex, Gemini, and Atomic Chat flows.
- `scripts/build.ts` defines the open-build bundle. It inlines feature flags, stubs unavailable internal modules, and shapes what functionality exists in `dist/cli.mjs` even if related source files are present.
- `python/` contains standalone provider/router helpers with separate Python tests; it is not the main CLI runtime.
- `vscode-extension/openclaude-vscode/` is a separate VS Code extension package with its own scripts and packaging flow.

## Repo-specific notes

- Main contributor workflow uses Bun, not npm.
- The shipped open build intentionally disables or stubs many Anthropic-internal features in `scripts/build.ts`; verify whether a feature is enabled in the build before changing code that appears wired up in source.
- If startup/provider behavior seems wrong, inspect both `src/entrypoints/cli.tsx` and `src/utils/providerProfile.ts` before changing downstream runtime code.
- If slash commands or skills behave unexpectedly, check `src/commands.ts`; if tools appear/disappear, check `src/tools.ts`.
