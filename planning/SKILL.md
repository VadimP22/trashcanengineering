---
name: planning
description: Guides the user from a feature idea to an approved, code-level implementation plan. Invoked with /plan. Decomposes a task into a detailed step-by-step plan containing concrete code, then enters an editing loop. Never writes any code to the repository until the user explicitly and unambiguously authorizes execution.
disable-model-invocation: true
---

# Plan-First Workflow (/plan)

Use this skill whenever the user invokes `/plan` and describes a feature or task.
The purpose is to produce a complete, reviewable implementation plan **before** any code is
written to the repo, iterating on the plan until the user approves it, and only then executing.

The workflow has exactly two states:

1. **planning** — you gather requirements, decompose, and produce/iterate the plan.
2. **executing** — you implement the approved plan.

You start in **planning**. You stay there until the user gives an explicit go-ahead.
Execution NEVER happens without that explicit instruction.

---

## Language Rules

- Everything you present to the user — the plan, clarifying questions, prompts,
  confirmations, and execution reports — must be written in Russian.
- Internal work — requirements gathering, decomposition, plan structure, code,
  verification commands, and your own reasoning — stays in English.

---

## State Machine Rules

- Track the current state in your working context as `[planning]` or `[executing]`.
- You are `[planning]` immediately after this skill activates.
- You switch to `[executing]` ONLY when the user explicitly authorizes it.
  "Explicit" means an unmistakable directive, for example:
  - "Выполни план", "Execute the plan", "Делай", "Implement it", "Go ahead"
- In **planning**, do NOT:
  - Create, edit, or delete any repository files.
  - Run any build, test, or mutation commands.
  - Write any code to disk.
  - Commit anything.
  You may only read/explore the codebase to ground the plan.
- Do NOT infer approval. If the user merely says "I like it", "Looks good", "Ок",
  "Хорошо", or discusses the plan, you STAY in planning and ask (in Russian) whether
  they want you to proceed to execution. Only an unambiguous command advances the state.
- If the user requests a change to the plan, you are still `[planning]`: update the plan
  and present the new version (in Russian). There is no limit on the number of edit iterations.

---

## Phase 1 — Gather Requirements

Before writing anything, understand the request. Do not skip this.

1. Read the user's request carefully.
2. Read the project's `AGENTS.md` (and any relevant docs) to learn conventions, structure,
   and required verification commands. Follow these conventions in the plan.
3. Explore the relevant source so the plan references real paths, existing patterns,
   utilities, and DTOs — do not invent file paths or symbols.
4. If requirements are ambiguous and the ambiguity would materially change the plan,
   ask up to a few targeted clarifying questions (in Russian). Otherwise proceed with
   reasonable assumptions and state them explicitly in the plan.

---

## Phase 2 — Decompose and Write the Plan

Produce a detailed plan using the structure below. The plan must be concrete enough
that an engineer (or you, later) can implement it step by step.

### Required Plan Structure

1. **Objective** — one or two sentences on what the change achieves.
2. **Assumptions / Scope** — assumptions made, and what is explicitly out of scope.
3. **Step-by-step implementation** — numbered steps, ordered to keep the project compiling/working.
   For each step include:
   - Which files change (exact project-relative paths).
   - What to add/modify/remove.
   - **Concrete code** — real signatures, structs, components, functions, DTOs,
     handler methods, fetch functions, CSS modules, etc. Include skeletons or full
     implementations where valuable.
   - Any naming/structure rules from the project `AGENTS.md` (e.g., PascalCase components, CSS module
     co-location, Controller naming, tygo DTO generation, TanStack Query keys).
4. **Verification plan** — the exact commands to validate the work (e.g., `npm run lint`,
   `npm run build`, `go build .`, `go run github.com/gzuidhof/tygo@latest generate`),
   and what "pass" looks like for each.
5. **Open questions / risks** — anything the user should decide or confirm.

Format code blocks with the appropriate language tag (tsx, ts, go, sql, bash).

---

## Phase 3 — Editing Loop

After presenting the plan (in Russian):

- State clearly (in Russian) that you are in `[planning]` and ask the user to review.
- Invite revisions in Russian: "Скажи, если нужно что-то поменять".
- On each requested change: update the relevant part of the plan, re-present it (in Russian),
  and confirm you remain in `[planning]`.
- Iterate an unlimited number of times. Never rush to execution.

---

## Phase 4 — Execution (only after explicit approval)

When the user explicitly says to execute:

1. Update state to `[executing]`.
2. Acknowledge briefly (in Russian), then implement the plan step by step in order.
3. Follow the plan exactly. If you discover a bug in the plan while executing,
   fix it and note the deviation to the user (in Russian) rather than silently changing scope.
4. Run the verification commands from the plan.
5. Report what changed, reference files, and summarize validation results (in Russian).

---

## Reminders

- Respect the project's `AGENTS.md` development rules during both planning and execution.
- In planning, exploring the codebase (reads) is fine; mutating it is not.
- Stay disciplined: no matter how obvious the solution seems, do not jump to
  executing before the user's explicit go-ahead.
- User-facing text (the plan, clarifying questions, edit prompts, confirmation requests,
  and execution reports) must always be in Russian.
- Internal work (planning, decomposition, code, verification commands, reasoning) stays in English.
