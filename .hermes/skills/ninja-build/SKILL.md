---
name: ninja-build
description: Build one module of data/spec-ninja-mode.md (SuperNinja-style local agent) in the agent-creator repo. Covers version lookup, small-file writes, the gate, repo traps and commits. Use for every Ninja Mode module.
version: 1.0.0
metadata:
  hermes:
    tags: [agent-creator, typescript, ninja-mode]
    requires_toolsets: [terminal, file]
---

# Ninja Mode: build one module

## Once per session
1. Read data/spec-ninja-mode.md in full, then packages/protocol/types.ts and
   packages/agent/tools/index.ts.
2. Run the gate and confirm it is green before changing anything. If it is
   red, stop and report; don't build on a red baseline.

## Per module
1. Find the module's row in the spec's Module breakdown; re-read the spec
   sections it depends on.
2. New dependency? `npm view <pkg> version`, then
   `npm install -E <pkg>@<version> -w <workspace>`. Read the docs for that
   exact version (Context7 MCP, else web_extract the official docs).
3. Write the module. ~200 lines max per file; split if bigger. Change
   existing files with patch, not full rewrites.
4. Typecheck coverage: packages/agent/tsconfig.json only includes index.ts,
   orchestrator.ts and tools/**. Add every new path (e.g. "llm/**/*.ts",
   "events.ts") to `include`, or tsc skips it silently.
5. Add or extend packages/agent/test/<name>.test.ts. No test may need LM
   Studio or the network: use a scripted fake LLM client.
6. Run the gate; fix until green. Treat LSP diagnostics in write results as
   errors to fix, not noise.
7. Commit just that module: `git commit -m "Ninja mode module N: <name>"`.
8. Report in <= 5 lines: module, files, last lines of gate output, anything
   deferred. Then the next module.

## Gate
    npx tsc --noEmit -p packages/agent
    node --test "packages/agent/test/*.test.ts"
From module 10: also `npx tsc --noEmit -p apps/web`.
Don't use `npm run typecheck` / `npm run lint`: broken until spec 3 lands.

## Spec Verification 3 (after module 5)
Run the eval's hidden orchestrator test without committing it:

    node -e "fs.copyFileSync('evals/hidden/orchestrator.hidden.test.ts','packages/agent/test/zz-hidden.test.ts')"
    node --test packages/agent/test/zz-hidden.test.ts
    node -e "fs.rmSync('packages/agent/test/zz-hidden.test.ts')"

## Repo traps (checked 2026-12-03)
- Runtime `import '@agent-creator/agent'` fails: its package.json points at
  dist/, which is never built (roadmap Step 3 known issue). Use relative .ts
  paths (e.g. `../agent/index.ts`) until Step 3 fixes the build.
- `packages/cli/bin.js` (the `jcode` bin) is broken: it imports
  `@agent-creator/cli`, which isn't a package. Module 9: start the server with
  `node packages/cli/serve.ts` and add a root npm script `serve`.
- `@agent-creator/protocol` has no build: `import type` only, never values.
- packages/agent/tsconfig.json has verbatimModuleSyntax and
  rewriteRelativeImportExtensions: type imports use `import type`; relative
  imports end in `.ts`.
- packages/agent/test/** is excluded from tsc. Tests are type-stripped, not
  type-checked, so keep test code simple.
- apps/web holds only package.json. Module 10 must add apps/web/tsconfig.json
  so tsc and the LSP can check the UI.

## Live LM Studio run (spec Verification 6)
Only when the user confirms LM Studio is running: GET
http://localhost:1234/v1/models, then run the live task. Otherwise stop and
ask. Never report a live check as passed without its output.
