---
name: code-quality-gate
description: Use when implementing, fixing, or updating any feature — enforces test coverage, type checking, linting, and build verification before committing. Triggers after any code change regardless of size, urgency, or pressure.
---

# Code Quality Gate

## Overview

**Every code change must pass four gates before commit: tests, types, lint, build.** No exceptions for size, urgency, or "it works in the browser."

**Violating the letter of these rules is violating the spirit of these rules.**

## The Four Gates

Run these in order, BEFORE any git commit. Use the project's own tooling first — fall back to the baseline stack only when the project has no configuration.

```dot
digraph quality_gate {
    "Code change complete" [shape=doublecircle];
    "Existing tests for this area?" [shape=diamond];
    "Update tests to cover new behavior" [shape=box];
    "Create new test file" [shape=box];
    "Run tests: npm test or npx vitest run" [shape=plaintext];
    "Tests pass?" [shape=diamond];
    "Fix code or tests until green" [shape=box];
    "Run type check: npx tsc --noEmit" [shape=plaintext];
    "Types pass?" [shape=diamond];
    "Fix type errors" [shape=box];
    "Run lint: npx eslint ." [shape=plaintext];
    "Lint pass?" [shape=diamond];
    "Fix lint errors" [shape=box];
    "Run build: npm run build" [shape=plaintext];
    "Build pass?" [shape=diamond];
    "Fix build errors" [shape=box];
    "Ready to commit" [shape=doublecircle];

    "Code change complete" -> "Existing tests for this area?";
    "Existing tests for this area?" -> "Update tests to cover new behavior" [label="yes"];
    "Existing tests for this area?" -> "Create new test file" [label="no"];
    "Update tests to cover new behavior" -> "Run tests: npm test or npx vitest run";
    "Create new test file" -> "Run tests: npm test or npx vitest run";
    "Run tests: npm test or npx vitest run" -> "Tests pass?";
    "Tests pass?" -> "Run type check: npx tsc --noEmit" [label="yes"];
    "Tests pass?" -> "Fix code or tests until green" [label="no"];
    "Fix code or tests until green" -> "Run tests: npm test or npx vitest run";
    "Run type check: npx tsc --noEmit" -> "Types pass?";
    "Types pass?" -> "Run lint: npx eslint ." [label="yes"];
    "Types pass?" -> "Fix type errors" [label="no"];
    "Fix type errors" -> "Run type check: npx tsc --noEmit";
    "Run lint: npx eslint ." -> "Lint pass?";
    "Lint pass?" -> "Run build: npm run build" [label="yes"];
    "Lint pass?" -> "Fix lint errors" [label="no"];
    "Fix lint errors" -> "Run lint: npx eslint .";
    "Run build: npm run build" -> "Build pass?";
    "Build pass?" -> "Ready to commit" [label="yes"];
    "Build pass?" -> "Fix build errors" [label="no"];
    "Fix build errors" -> "Run build: npm run build";
}
```

### Gate 1: Tests

**Before writing tests, discover what the project uses:**
```bash
# Check package.json for test runner and scripts
cat package.json | grep -E "test|vitest|jest"
# Check for existing test files to follow conventions
find src -name "*.test.*" -o -name "*.spec.*" | head -10
```

**If tests exist for the changed area:** Update them to cover the new/changed behavior. New functionality = new test cases.

**If no tests exist:** Create a test file following project conventions.

**Baseline stack** (when project has no test config): Vitest + React Testing Library.

**Run tests:**
```bash
npm test                    # Use project's test script first
npx vitest run             # Fallback
npx vitest run path/to/file # Run specific test file
```

### Gate 2: Type Checking

```bash
npx tsc --noEmit           # Default
npm run typecheck           # If project defines one
```

Fix all type errors before proceeding. Do not use `@ts-ignore` or `any` to skip errors.

### Gate 3: Linting

```bash
npx eslint .               # Default
npm run lint                # If project defines one
```

Use the project's ESLint config. If none exists, run with recommended rules. Fix lint errors — do not disable rules to pass.

### Gate 4: Build

```bash
npm run build              # Most common
npx next build             # Next.js projects
npx tsc                    # TypeScript-only projects
```

The build must succeed. If it fails, the code is not ready to commit.

## The Rule

**All four gates must pass BEFORE `git add` or `git commit`.** Not after. Not "later." Not "tomorrow." Before.

**No exceptions:**
- Not for 1-line changes
- Not for "simple" fixes
- Not for production emergencies
- Not for deploy window pressure
- Not when you "already manually tested it"
- Not when "existing tests should cover it"

If you changed behavior, you test that behavior. Period.

## Red Flags — STOP and Run the Gates

If you catch yourself thinking any of these, STOP. You are about to skip a gate:

- "It's just a small change"
- "Existing tests already cover this"
- "I manually tested it in the browser"
- "The deploy window is closing"
- "I'll add tests later / tomorrow / in the next PR"
- "This is too simple to need tests"
- "Running the build would take too long"
- "The lint errors are just style issues"
- "Type checking will pass, it compiled fine"
- "This is an emergency, ship it now"

**All of these mean: Run the four gates. Now.**

## Rationalization Table

| Excuse | Reality |
|--------|---------|
| "It's a 3-line change" | 3-line changes break production. Test it. |
| "Existing tests cover the pattern" | Existing tests can't test functionality that didn't exist before. New behavior = new test. |
| "I manually tested it" | Manual testing is not reproducible. Automated tests prevent regressions. |
| "Deploy window closes in 10 minutes" | Shipping untested code costs more than missing a window. |
| "Surgical precision — just the fix" | Surgical precision means verifying your surgery worked. Run the gates. |
| "The tech lead said ship it now" | The tech lead didn't say ship it broken. Tests take minutes, not hours. |
| "I'll add tests in the next PR" | You won't. And even if you do, the code is unprotected until then. |
| "Running all four gates is overkill" | Type errors, lint violations, and build failures in production are overkill. |
| "Tests slow me down" | Debugging untested code in production is slower. |

## Quick Reference

| Gate | Command | Fallback | Fix Strategy |
|------|---------|----------|-------------|
| **Tests** | `npm test` | `npx vitest run` | Fix code or update test expectations |
| **Types** | `npm run typecheck` | `npx tsc --noEmit` | Fix types, never use `any` to bypass |
| **Lint** | `npm run lint` | `npx eslint .` | Fix violations, don't disable rules |
| **Build** | `npm run build` | `npx tsc` | Fix until clean build |

## Project Discovery

Before running gates, discover the project's configuration:

```bash
# 1. Check what scripts exist
cat package.json | grep -A 20 '"scripts"'

# 2. Check for config files
ls -la tsconfig*.json .eslintrc* eslint.config.* vitest.config.* jest.config.*

# 3. Use project scripts when they exist — they have the right flags and paths
```

**Always prefer project-specific commands** (`npm run test`, `npm run lint`, `npm run build`) over direct tool invocation. The project may have custom configurations, paths, or flags.

## Common Mistakes

**Committing before gates pass:** The gates exist to catch problems before they reach the repo. Running them after commit defeats the purpose.

**Skipping tests for "small" changes:** The baseline testing showed that agents drop all quality gates for small changes under time pressure. Size of change does not correlate with size of breakage.

**Only running tests, skipping types/lint/build:** Tests alone don't catch type errors, style violations, or build failures. All four gates serve different purposes.

**Using `any` or `@ts-ignore` to pass type checking:** This silences the error without fixing it. The type error is telling you something — listen.

**Disabling ESLint rules to pass lint:** Same as above. Fix the code, not the checker.
