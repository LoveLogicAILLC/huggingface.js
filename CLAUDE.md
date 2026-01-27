# CLAUDE.md - AI Assistant Guide for huggingface.js

This document provides essential information for AI assistants working with the huggingface.js repository.

## Repository Overview

This is a **monorepo** containing official Hugging Face JavaScript/TypeScript libraries for interacting with the Hugging Face ecosystem. The codebase targets modern browsers, Node.js >= 18, Bun, and Deno.

## Package Structure

The repository contains 13 packages in `/packages`:

| Package | Description |
|---------|-------------|
| `@huggingface/inference` | TypeScript wrapper for HF Inference API and third-party providers |
| `@huggingface/hub` | Utilities to interact with the Hugging Face Hub (repos, files, commits) |
| `@huggingface/agents` | Multi-modal agents using HF models |
| `@huggingface/tasks` | ML task definitions and metadata (ESM/CJS) |
| `@huggingface/jinja` | Minimalistic Jinja templating engine for ML chat templates |
| `@huggingface/gguf` | GGUF parser for remotely hosted files (Node >= 20) |
| `@huggingface/dduf` | DDUF (Diffusers Unified Format) compliance checker |
| `@huggingface/blob` | URL/file to Blob conversion utilities |
| `@huggingface/languages` | ISO-639 language list |
| `@huggingface/space-header` | Space header component for external use |
| `@huggingface/widgets` | Svelte-based UI components |
| `@huggingface/tasks-gen` | Code generator for tasks |
| `@huggingface/doc-internal` | Internal documentation utilities |

### Standard Package Layout

```
packages/<name>/
├── src/              # TypeScript source code
│   └── index.ts      # Main entry point
├── test/             # Test files (not nested in src)
├── dist/             # Built output (generated)
├── package.json
├── tsconfig.json
├── .eslintignore
└── .prettierignore
```

## Quick Commands

```bash
# Setup
sudo corepack enable
pnpm install

# Building
pnpm -r build                    # Build all packages
pnpm build --filter <package>    # Build specific package

# Testing
pnpm -r test                     # Run all tests
pnpm test --filter <package>     # Test specific package
pnpm test -- -t "test name"      # Run specific test by name

# Code Quality
pnpm -r format                   # Format all code
pnpm -r format:check             # Check formatting
pnpm -r lint                     # Lint and fix
pnpm -r lint:check               # Check linting
pnpm -r check                    # TypeScript type checking

# Browser Tests (where applicable)
pnpm test:browser --filter <package>
```

## Development Workflow

### Package Manager

**pnpm@8.10.5** is required - enforced via `packageManager` field. Always use `pnpm install`, not `npm install`.

### Workspace Dependencies

Use `workspace:^` syntax for local package references:
```json
"dependencies": {
  "@huggingface/tasks": "workspace:^"
}
```

### Build Patterns

Two main build approaches exist:

1. **tsup + tsc** (most packages):
   ```bash
   tsup src/index.ts --format cjs,esm --clean && tsc --emitDeclarationOnly --declaration
   ```

2. **tshy** (tasks package):
   Configured via `tshy` field in package.json for dual ESM/CJS builds.

3. **tsup.config.ts** (hub, agents, blob, space-header):
   Custom configs generating both node and browser builds (`dist/browser/`).

### Export Conventions

All packages use conditional exports:
```json
"exports": {
  "types": "./dist/src/index.d.ts",
  "require": "./dist/index.cjs",
  "import": "./dist/index.js"
}
```

## Code Style Rules

### ESLint (Strict TypeScript)

Key enforced rules:
- `@typescript-eslint/no-explicit-any`: error - No `any` types
- `@typescript-eslint/no-non-null-assertion`: error - No `!` assertions
- `@typescript-eslint/consistent-type-imports`: error - Use `import type`
- `@typescript-eslint/consistent-type-definitions`: ["error", "interface"] - Prefer interfaces
- `@typescript-eslint/explicit-module-boundary-types`: error - Explicit return types

### Prettier

- **Tabs** for indentation (not spaces)
- **Semicolons** required
- **Print width**: 120 characters
- **Trailing commas**: ES5 style

### Type Conventions

```typescript
// Use interface over type
interface MyConfig {
  option: string;
}

// Use type imports
import type { SomeType } from "./types";

// Explicit return types on exported functions
export function getData(): Promise<Data> { ... }
```

## Testing

### Framework

Uses **Vitest** for all testing.

### Test Patterns

```bash
# Run all tests
pnpm test

# Run specific test
pnpm test -- -t "test name"

# Browser tests
pnpm test:browser
```

### VCR Testing (Inference Package)

The inference package uses VCR-style HTTP recording:
- `VCR_MODE=playback` in CI (uses recorded `tapes.json`)
- `VCR_MODE=record` to record new interactions

### Browser Test Exclusions

Some tests are node-specific and excluded from browser runs (file system operations, cache management, etc.).

## CI/CD Pipeline

### Testing Workflow (`test.yml`)

Three jobs run on PRs:
1. **node**: Node.js tests with VCR playback
2. **browser**: Chrome headless browser tests
3. **e2e**: End-to-end testing with mock npm registry (verdaccio)

### Monorepo Optimization

CI uses `git merge-base` to only test changed packages:
```bash
pnpm install --filter ...[$SINCE]...
pnpm build --filter ...[$SINCE]...
pnpm test --filter ...[$SINCE]...
```

### Environment Variables

Tests may require:
- `HF_TOKEN` - Hugging Face API token
- `HF_FAL_KEY`, `HF_REPLICATE_KEY`, `HF_SAMBANOVA_KEY`, `HF_TOGETHER_KEY` - Provider keys

### Publishing

Each package has its own `{package}-publish.yml` workflow:
- Manual trigger with semantic version bump (patch/minor/major)
- Updates version, creates git tag, publishes to npm

## Adding a New Package

1. Add package name to `pnpm-workspace.yaml`
2. Create `packages/<name>/package.json` (use `packages/hub/package.json` as template)
3. Run `pnpm install` at root
4. Add doc command to `packages/doc-internal/package.json`
5. Create `.github/workflows/<name>-publish.yml`
6. Add to main `README.md`
7. Add `tsup.config.ts` or use inline build command
8. Copy `.prettierignore` from another package
9. Add `tsconfig.json`

## Key Conventions

### Dependencies

Minimize runtime dependencies. The codebase aims to be lightweight with few external deps.

### Pull Requests

- Keep changes scoped to the PR subject
- Consider using [Gitmoji](https://gitmoji.dev/) prefix for PR titles (not required)

### Commit Messages

Follow conventional patterns. Example prefixes from recent commits:
- 🔖 for version tags
- Standard descriptive messages for features/fixes

### Package Versioning

Each package has independent versioning. Releases are manual via GitHub workflow dispatch.

## E2E Testing

The `/e2e` directory contains integration tests:
- `e2e/ts/` - TypeScript Node.js project
- `e2e/svelte/` - SvelteKit application
- `e2e/deno/` - Deno import test
- `e2e/yarn/` - Yarn compatibility test

E2E tests use verdaccio mock registry to test packages as if published to npm.

## Important Files

| File | Purpose |
|------|---------|
| `pnpm-workspace.yaml` | Defines workspace packages |
| `.eslintrc.cjs` | ESLint configuration |
| `.prettierrc` | Prettier configuration |
| `CODEOWNERS` | Package ownership for reviews |
| `scripts/check-deps.ts` | Dependency consistency checker |

## Common Tasks

### Fix Linting Errors
```bash
pnpm -r lint        # Auto-fix where possible
pnpm -r format      # Fix formatting
```

### Type Check Without Building
```bash
pnpm -r check
```

### Test a Specific Package
```bash
pnpm test --filter @huggingface/inference
```

### Build and Test Changed Packages Only
```bash
SINCE=$(git merge-base origin/main HEAD)
pnpm build --filter ...[$SINCE]...
pnpm test --filter ...[$SINCE]...
```
