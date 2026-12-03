# SPEC 6 — Ninja Mode (SuperNinja-style local agent)

Docs-only spec. Status: module breakdown awaiting confirmation.

## Goal
The local platform works like super.myninja.ai: you give it a goal, it gets
its own computer, shows a plan, works on its own while you watch, and hands
back finished, verified files. Runs on LM Studio only (no cloud).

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
| Web research | `fetch_url` tool (text only); real browser is later work | tools pattern |

Out of scope for v1: swarm (spec 5 stays gated), image/slide generation,
public deploys, cloud models.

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
| 2 | packages/agent/llm/client.ts | OpenAI-compatible chat call. Env AGENT_LLM_URL (default http://localhost:1234/v1), AGENT_LLM_MODEL (default omnicoder-9b). Non-streaming first | - |
| 3 | packages/agent/llm/tool-calls.ts | registry -> OpenAI tools JSON; parse tool_calls + XML fallback | tools/index.ts |
| 4 | packages/agent/events.ts | emitter + append to `<ws>/.agent/events.jsonl`; replay(ws) | protocol |
| 5 | packages/agent/orchestrator.ts (edit) | roadmap Step 2 runTask + runStep hook, emits events | 4 |
| 6 | packages/agent/llm/planner.ts | objective -> <= 7 steps as JSON; one retry on bad JSON | 2 |
| 7 | packages/agent/llm/step-loop.ts | per-step loop: budgets, clipping, context trimming | 2, 3, 5 |
| 8 | packages/agent/tools/web.ts, ask.ts | fetch_url (http/https only, 200 KB cap), ask_user | tools pattern |
| 9 | packages/cli/serve.ts | `jcode serve` on node:http: POST /api/tasks; GET /api/tasks/:id/events (SSE: replay, then live); POST /api/tasks/:id/reply; GET /api/tasks/:id/files/* (read-only, sandboxed) | 4-7 |
| 10 | apps/web/src/* | spec 1 shell + the layout below | 9 |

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
- Stack stays vanilla TS + Vite (what apps/web has). No new UI framework.

## Gating
- Modules 1-5 = roadmap Step 2; then roadmap Step 3 / spec 3 (verify gate).
- Modules 9-10 = spec 1 (chat shell). Still blocked until Step 2 is green.
- Eval impact: module 5 and the verify gate are what eval tasks T09/T12/T13
  grade. evals/run.ts copies the working tree, so once they land those tasks
  pass with no agent. Before merging them, pin the eval sandbox to a baseline
  commit (`git archive <sha>` instead of copying the tree), or accept that
  the score history resets.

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
