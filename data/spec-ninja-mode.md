# SPEC 6 — Ninja Mode (SuperNinja-style local agent)

Status: ready to build. Builder: Hermes Agent (reads AGENTS.md + this spec).

## Goal
The local platform works like super.myninja.ai: you give it a goal, it gets
its own computer, shows a plan, works on its own while you watch, and hands
back finished, verified files. The finished product runs on local models
only (LM Studio, or any OpenAI-compatible local server). No cloud.

## Build rules (Hermes)
- Newest resources: before adding any dependency, look up its latest stable
  version (npm view <pkg> version), use it, and pin it exactly. Don't rely
  on remembered versions. Same for APIs: check the installed LM Studio
  version and its docs before using an endpoint.
- Baseline protocol is OpenAI-compatible `/v1/chat/completions` with `tools`
  (works on LM Studio, Ollama, llama.cpp). Newer server features (LM Studio
  `/v1/responses`, its MCP support) are optional and go behind a config flag.
- Model is never hardcoded: AGENT_LLM_MODEL, else the first model returned
  by GET /v1/models. So the newest model you load is picked up automatically.
- AGENTS.md file-size and verify rules apply. Build in module order; run
  typecheck + tests after each module; stop at each Verification step.
- Step 0 (Gating) is done. Don't edit evals/.
- Hermes context lives in `.hermes.md` (loaded instead of AGENTS.md) and
  the project skill `.hermes/skills/ninja-build/SKILL.md`.

## Feature map (SuperNinja -> local equivalent)
| SuperNinja | Local equivalent | Built on |
|---|---|---|
| Own VM per task | Per-task workspace `~/.agent-creator/tasks/<taskId>/`; every tool sandboxed to it | tools/sandbox.ts (+ T15 symlink fix) |
| Plan first, live todo list | Planner emits <= 7 steps into Task.steps; checklist updates live | Task, TaskStep |
| Works autonomously | LLM tool loop per step: think -> 1 tool call -> observe -> repeat | roadmap Step 2 runTask |
| "Ninja's computer" panel | Right pane: Terminal / Editor / Files, driven by tool events | AgentEvent |
| Replay | Timeline slider over the persisted event log | events.jsonl |
| Runs in background | Server owns the task; UI only views it; reconnect replays the log | SSE |
| Asks when stuck | `ask_user` tool sets status 'blocked' until the user replies | TaskStatus |
| Verifies before handing back | Verification phase; final report states real status | VerificationResult |
| Deliverables | Files in `<workspace>/outputs/`, listed in the final message | FileChange |
| Web research | v1: `fetch_url` (text). Phase 2: real browser + Browser view | tools pattern |
| Extra tools/integrations | Phase 2: MCP servers' tools join the registry | tools pattern |

Out of scope: swarm (spec 5 stays gated), image/slide generation, public
deploys, cloud models.

## Speed budget (9B model at 10-30 tok/s)
SuperNinja spends large cloud context. Locally every token costs seconds.
- System prompt <= 400 tokens. Tools sent as native OpenAI `tools`, never
  pasted as prose.
- Tool results clipped to 2,000 chars before they go back to the model. The
  full output stays in the event log for the UI.
- Context = system + objective + plan + last 6 turns. Older turns become
  one-line summaries built in code (no extra model call).
- Plan <= 7 steps. Budgets: 8 tool calls per step, 40 per task, 30 min per
  task. Hitting a cap sets status 'blocked' with the reason.
- All numbers above are config defaults tuned for a ~9B model; a bigger
  model can raise them without code changes.
- One tool call per model turn (small models get parallel calls wrong).
- Accept calls from structured `tool_calls` AND from `<function=...>` text
  with or without `<tool_call>` tags (same recovery as evals/RESUME.md fix).

## Lifecycle (one task)
understanding -> planning -> implementation (loop per step) -> verification -> complete
- Uses existing EventTypes plus 5 new ones added to the primary union:
  task.completed, task.failed, plan.updated, message.created,
  user.input.requested.
- A tool failing twice for the same reason -> re-plan once. A second failure
  -> task 'failed' with the last error.
- Never report success without a passing verification check.

## One orchestrator, two step runners
Keep roadmap Step 2's contract (eval T13) and add one optional argument:
`runTask(objective, workspace, planner, runStep?)`.
- Default `runStep` = `executeTool(step.tool, step.args)` (Step 2 behaviour).
- Ninja mode passes the LLM step loop as `runStep`. It returns a ToolResult
  (reused type, no new one). LLM-planned steps use `tool: 'agent'`,
  `args: { goal }`.
No second orchestrator, no parallel types.

## Module breakdown (each file < 200 lines; build in this order)
| # | File | Does | Needs |
|---|---|---|---|
| 1 | packages/protocol/types.ts (edit) | add the 5 EventTypes; nothing else | - |
| 2 | packages/agent/llm/client.ts | OpenAI-compatible chat call. AGENT_LLM_URL (default http://localhost:1234/v1); model per Build rules. Non-streaming first | - |
| 3 | packages/agent/llm/tool-calls.ts | registry -> OpenAI tools JSON; parse tool_calls + XML fallback | tools/index.ts |
| 4 | packages/agent/events.ts | emitter + append to `<ws>/.agent/events.jsonl`; replay(ws) | protocol |
| 5 | packages/agent/orchestrator.ts (edit) | roadmap Step 2 runTask + runStep hook, emits events | 4 |
| 6 | packages/agent/llm/planner.ts | objective -> <= 7 steps as JSON; one retry on bad JSON | 2 |
| 7 | packages/agent/llm/step-loop.ts | per-step loop: budgets, clipping, context trimming | 2, 3, 5 |
| 8 | packages/agent/tools/web.ts, ask.ts | fetch_url (http/https only, 200 KB cap), ask_user | tools pattern |
| 9 | packages/cli/serve.ts | `jcode serve` on node:http: POST /api/tasks; GET /api/tasks/:id/events (SSE: replay, then live); POST /api/tasks/:id/reply; GET /api/tasks/:id/files/* (read-only, sandboxed) | 4-7 |
| 10 | apps/web/src/* | spec 1 shell + the layout below | 9 |

Phase 2 (only after v1 Verification 1-7 pass):
| # | File | Does | Needs |
|---|---|---|---|
| 11 | packages/agent/tools/browser.ts | `browse` tool on Playwright (latest): open URL, click, type, read text, screenshot to `<ws>/.agent/shots/`. Adds a Browser view to the computer pane | 8, 10 |
| 12 | packages/agent/tools/mcp.ts | MCP client on the official MCP TypeScript SDK (latest): tools from servers listed in `~/.agent-creator/mcp.json` join the registry as `mcp__<server>__<tool>` | 3 |

## UI (visual tokens from spec-chat-ui-redesign.md)
Two panes, 40/60. Stacked below 900px.
- Left, chat: goal, agent messages, collapsible tool cards
  ("Ran `npm test`: exit 0, 1.2s"). Plan checklist pinned on top; each step
  shows an icon AND a text status.
- Right, computer: header names the current action. Views: Terminal
  (command + output), Editor (file after write/edit), Files (workspace tree,
  click to open). Follows live; a timeline slider scrubs past events;
  "Jump to live" button.
- Composer at the bottom. While blocked on ask_user, it answers the question.
- Final message: verified / not verified, summary, deliverables list.
- Stack: Vite + TypeScript (apps/web) with React, latest stable. The repo's
  React Doctor CI already expects React. No CSS framework: tokens from
  spec-chat-ui-redesign.md as CSS variables.

## Gating
- Step 0 [DONE 2026-12-03]: evals/run.ts builds every sandbox from the
  tracked files of baseline commit ed2e2ac (temp git index + checkout-index;
  override with --base <sha>), not the working tree. Result: --agent none
  0/18; --agent reference 18/18 (on Node 22 run it with
  NODE_OPTIONS=--test-reporter=spec, or T04/T11 can't parse the test count).
- Modules 1-5 = roadmap Step 2; then roadmap Step 3 / spec 3 (verify gate).
- Modules 9-10 = spec 1 (chat shell). Still blocked until Step 2 is green.
- Why Step 0: module 5 and the verify gate are what eval tasks T09/T12/T13
  grade. Without the pin, once they land those tasks pass with no agent and
  the score history stops meaning anything.

## Verification
1. `npm run verify` passes (once spec 3 has landed).
2. tool-calls.ts unit test: parses a structured call and an XML
   `<function=...>` call without `<tool_call>`; rejects garbage. Recorded
   fixtures only, no live model.
3. evals/hidden/orchestrator.hidden.test.ts passes against module 5.
4. Fake-LLM end-to-end (runs without LM Studio): a scripted client drives
   "create outputs/hello.txt containing hi, then read it back" through
   planner + step loop. Assert file content, event order
   (task.created ... task.completed) and status 'completed'.
5. Budget: a fake LLM that never finishes stops at 8 calls for the step,
   status 'blocked', reason names the step budget.
6. Live (manual, LM Studio running): `jcode serve`, open the UI, submit
   "Write outputs/fizzbuzz.py printing FizzBuzz for 1-15, run it, save the
   output to outputs/result.txt". Pass = plan shown, Terminal view shows the
   python run, result.txt is correct, final message says verified, and a page
   reload replays the whole run.
7. Safety: fetch_url refuses non-http(s) schemes; the files endpoint refuses
   any path outside the task workspace.
8. Phase 2 browser: the live task "Open https://example.com and save its
   heading to outputs/heading.txt" passes, and the Browser view shows the
   screenshot during replay.
9. Phase 2 MCP: with one MCP server configured, its tools appear in the
   registry and one call succeeds; with mcp.json missing, startup still works.

## Hermes setup (once, in PowerShell; run these yourself, not via Hermes)
    cd "$HOME\Desktop\agent creator"   # the repo; NOT your home folder
    git fetch origin
    git checkout ccr-117d6ddc-q02az3   # or merge PR #1, then: git checkout main; git pull
    npm install
    hermes skills trust                 # trusts this git checkout -> loads ninja-build
    hermes mcp add context7 --command npx --args -y @upstash/context7-mcp   # global; once
Never pass a path to `hermes skills trust` to get around "Not inside a git
checkout": that means you're in the wrong folder.
Context7 serves current library docs, so APIs match the versions installed.
Start `hermes` from the repo folder: that also trusts it for TypeScript LSP
diagnostics on every write. Default toolsets (hermes-cli) already cover file,
terminal, web, browser, todo, delegation and code execution.

## Hermes kickoff (/goal with deterministic gates)
    /goal Build data/spec-ninja-mode.md v1, modules 1-10 in order, one commit per module, using the ninja-build skill
    verify: spec Verification 2, 3, 4, 5 and 7 pass, with command output shown for each
    constraints: never edit evals/; extend packages/protocol/types.ts only; no file over ~200 lines
    boundaries: packages/, apps/web/, data/, docs/, root package.json
    stop when: a module needs a decision the spec doesn't make, or a check needs LM Studio running
    /goal gate add npx tsc --noEmit -p packages/agent
    /goal gate add node --test "packages/agent/test/*.test.ts"
Raise `goals.max_turns` in ~/.hermes/config.yaml (default 20) to ~60 for the
whole build, or `/goal resume` at each pause. Phase 2 is a separate goal.
