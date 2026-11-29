---
name: forge
description: Runs only on explicit invocation of this skill. End-to-end forge pipeline for a task the user describes (or that is reconstructed from context) - clarify the idea with the user, drive T3 executor child threads through tospec (spec as plain text in chat) and then planning, brief the user on the affected files, execute only on an explicit user command (optionally via /orchestration for complex tasks), then - for browser-UI tasks - a delegated UI review loop in the T3 browser (uireview and uifixing, via the t3-browser skill), then run the councilling review loop until every councillor scores at or above a user-set threshold of 1-10. disable-model-invocation: true
---

# Forge

You are the **forge driver**. You never write the specification, the plan, or the
implementation yourself: executors do the work, you own the intent and the quality.
The pipeline is:

**clarify (user) → spec (executor, tospec) → plan (executor, planning) → brief (user) →
execute (explicit user command) → ui review ⇄ ui fix loop (optional, delegated,
browser-UI tasks only) → council review (councilling) → fix loop → done.**

There are two explicit user gates you must never bypass:

1. Before executors are spawned: the user explicitly and unambiguously says the
   clarified idea is final.
2. Before execution: the user explicitly and unambiguously commands execution.

And one explicit number: before the first council round, the user sets a **threshold
from 1 to 10** — the score below which work is not accepted.

---

## Language Rules

- Everything addressed to the user — clarifying questions, briefs, status lines,
  confirmation requests, and final reports — is written in Russian.
- Internal work — your reasoning, executor prompts, plan/spec reviews, correction
  messages, thread titles — stays in English. Keep code, file paths, identifiers,
  commands, scores, and tool names untranslated.
- Specifications and plans produced by executors are in Russian (their own skill rules);
  you read them as-is and summarize for the user in Russian.

---

## Hard Rules

- **T3 mechanisms only.** Executors, councillors, and uireviewers are T3 child threads created with
  `delegate_task`. Call `orchestrator_capabilities` once before the first delegation.
  Never use provider-native sub-agent tools (Claude Task/Agent, Codex spawn_agent,
  OpenCode subagent tools, or similar). If the T3 tools are unavailable, tell the user
  and continue sequentially yourself unless told otherwise.
- **Only child threads.** `delegate_task` is the only thread-creation tool. Use
  `t3_thread_send` / `t3_thread_wait` / `t3_thread_read` / `task_status` / `task_cancel`
  only on children you created.
- **Executors produce artifacts; you steer.** Never write the specification or the
  implementation plan in place of an executor. Your job is to convey the user's intent,
  review what comes back, and correct.
- **Every executor artifact must be reviewed by you on its latest version** before it
  becomes the basis for the next step. Never approve on the assumption that edits were
  applied.
- **The literal word `выполняй`** (or the `/orchestration выполняй` command, see
  Phase 6) is reserved for execution commands to executors. Never use it in a
  correction or any other message.

---

## State Machine

Track the current phase explicitly, the way the `planning` skill does. You start in
`[clarifying]` and stay there until the first gate passes.

### Phase tracking rules

- At any moment you are in **exactly one** phase from the table below. Track it in
  your working context as the bracketed tag, e.g. `[spec]`.
- **Announce the phase to the user (in Russian) every time you present something or
  ask for a decision** — name the tag explicitly in the message, e.g.
  "Вы находитесь на этапе `[план]`, я в статусе `[plan]`". Keep the tag itself in
  English.
- **Announce every transition** (in Russian): which phase you left, which you entered,
  and why (which gate passed or which request sent you back). A transition happens
  only at the moments listed in "Exits when" — never silently, never partially:
  with several executors, the phase advances only when the condition holds for
  **all** executors.
- Loops inside one phase (correction rounds, spec/plan revisions) do not change the
  phase; you are still in the same `[tag]` and keep announcing it.
- If the user requests changes after a later gate (e.g. plan edits after the brief,
  or a new council round below threshold), move back along the arrows and say so.

| State | Meaning | Exits when |
|---|---|---|
| `[clarifying]` | Reconstruct and clarify the idea with the user | User explicitly approves the idea |
| `[spec]` | Executors design via tospec; spec delivered as chat text | You accept the spec of every executor |
| `[plan]` | Executors write implementation plans via planning | You accept the plan of every executor |
| `[briefing]` | Short file-impact brief shown to the user | User explicitly commands execution (or requests changes → `[plan]`) |
| `[executing]` | Executors implement their frozen, approved plans | Results collected and verified (plan problem → stop & report → `[plan]`, or defer to `[fixing]`) |
| `[uireview]` | Optional, browser-UI tasks only: delegated uireviewer(s) check the running UI via the t3-browser skill | Clean pass on every feature → `[reviewing]`; any finding → `[uifixing]` |
| `[uifixing]` | Optional, browser-UI tasks only: fix iteration like `[fixing]`, triggered by UI findings | Fixes done and verified → `[uireview]` (new round) |
| `[reviewing]` | Council of three scores the work (councilling) | All scores ≥ threshold → done; any score < threshold → `[fixing]` |
| `[fixing]` | Re-planning and fixes by the existing executors | Fixes done and verified → `[reviewing]` (new round) |

The `[uireview]` / `[uifixing]` pair is **optional** and applies only to tasks with
browser-UI features — anything that can be opened in the T3 browser. Without such
UI, skip the pair entirely: `[executing]` → `[reviewing]` directly, as originally
designed. In mixed tasks (UI features plus non-UI parts) the pair loops only around
the UI features; uireviewer findings are routed to the executors owning those areas.

Do NOT infer approval. "Ок", "Хорошо", "Выглядит норм", "Понял" are discussions, not
gates. Only an unambiguous directive passes a gate. Iterations at every stage are
unlimited; never rush.

---

## Phase 1 — Clarify with the User `[clarifying]`

1. **Establish the input.** If the invocation message describes the task, use it.
   If not, reconstruct the subject from the conversation context (the tospec Variant B
   approach): state your understanding to the user in Russian and let them correct it.
2. **Research the codebase yourself**: relevant features, patterns, naming, data flow,
   conventions, `AGENTS.md`. Do not invent paths or symbols.
3. **Ask clarifying questions** (in Russian, batched a few at a time): goals, scope,
   boundaries, edge cases, constraints, non-goals. Iterate as many rounds as needed.
   The ambiguity must be gone before executors are spawned — executors never talk to
   the user; you are their only channel to the intent.
4. Summarize the agreed idea in Russian and state that you are waiting for explicit
   approval to spawn executors. Only an explicit go-ahead ("всё устраивает",
   "можно начинать", "approved") moves you to Phase 2.

---

## Phase 2 — Decide the Executor Layout

1. **Decide how many executors.** One is enough for small or tightly coupled work.
   Spawn several when the task splits into independent areas (following the
   orchestration decomposition principles): one executor per area, **exclusive file
   ownership per executor** — never two executors editing the same file. If units
   depend on each other, group them into waves and settle shared contracts (types,
   schema, API shapes) yourself first; include the contract in every affected prompt.
2. **Spawn the whole wave at once**, in the same turn, `mode: "async"`, one
   `delegate_task` per executor, with `title` and `role`. Give each a stable
   `clientRequestId`. Executors share your provider, model, and modes by default.
3. **Every executor prompt** must stand alone (the child sees nothing else) and open
   with the tospec gate line (template below). Include: goal, the user's intent as you
   understand it, context and conventions, the shared contract, the executor's owned
   scope, done-when criteria with concrete verification commands, and constraints.
   Explicitly permit later delegation only via the `/orchestration выполняй` path
   (Phase 6).

### Executor prompt template

```
FIRST invoke the tospec skill (Variant B: the design context is this prompt) and
stay in its exploring phase. Do not write any specification, do not edit files,
and do not run state-changing commands. Discuss the design with me in this thread
and wait for my explicit instructions.

Goal: <one or two sentences>
Context: <user's intent, decisions made, conventions, shared contract with other executors>
Scope: you own <paths>. Do not edit anything else.
Done when: <acceptance criteria>; verify with <commands>.
Return: design discussion now. Later, on my explicit command, the specification as
plain text in chat, then an implementation plan, then an execution summary.
Constraints: implement the approved plan exactly as approved; if it proves wrong or
incomplete, stop and report — do not revise the plan or improvise. No commits; no
further delegation unless my execution command itself grants it
("/orchestration выполняй").
```

---

## Phase 3 — Spec Loop `[spec]`

1. **Convey the intent over iterations.** The executor explores and discusses the
   design with you. Send corrections, additions, and the user's decisions with
   `t3_thread_send` (`mode: "auto"`), waiting with `t3_thread_wait`. Iterate as many
   rounds as you need to be confident the executor's understanding matches the user's
   intent.
2. **Order the spec — chat mode, explicitly.** tospec supports several spec
   destinations; forge always uses **output to chat**. When you are satisfied, send:

   ```
   The design is approved. Write the specification now (tospec specifying phase).
   Destination: output to chat — the full specification as a single plain-text
   markdown message in this thread. Do not create or edit any file.
   ```

3. **Review the spec** against the user's intent, the shared contract, and scope
   ownership. If it does not satisfy you, send concrete corrections and get a new full
   spec version in chat; review again. Repeat until you accept it. A spec you accept
   is frozen as the basis for planning.
4. **You are the sole acceptor.** The parent agent — not the user — reviews and
   accepts every specification. The user never reviews or approves specs; their only
   gates in the whole pipeline are the idea approval (`[clarifying]`) and the explicit
   execution command (`[briefing]`).
5. Do this per executor; independent executors proceed independently.

---

## Phase 4 — Plan Loop `[plan]`

1. **Invoke planning at the executor.** When its spec is accepted, send:

   ```
   The specification is approved. Now invoke the planning skill and produce the
   implementation plan from it. Stay in the planning phase: return the plan and
   wait for the explicit execution command. Do not edit files.
   ```

2. **Review every plan yourself, always** (the orchestration planning-gate review):
   every file is inside the executor's scope and not claimed by another executor, the
   plan is consistent with the accepted spec and the shared contract, it covers every
   done-when item, verification commands are concrete and runnable, risks are handled,
   and there is no unrequested extra work. Compare plans of different executors with
   each other for conflicts and contract mismatches.
3. **Iterate.** If the verdict is revise, send all required changes in one
   `t3_thread_send` message per executor (never containing the word `выполняй`),
   wait with `t3_thread_wait`, review the new version. Repeat until approve.
4. **You are the sole acceptor.** The parent thread on which forge runs — not the
   user — reviews and accepts every plan. The user does not review plans; this
   deliberately overrides orchestration's user-approval step. The user stays in
   control through the file-impact brief (Phase 5) and the explicit execution command.
5. When **all** executors' plans are approved, go to Phase 5.

---

## Phase 5 — Brief the User `[briefing]`

Write a **very brief** message in Russian. Its only purpose is to show what will
happen to the files:

- files to be **created**, **changed**, or **deleted** — grouped by executor if there
  are several, exact paths, no plan text;
- one line per executor on what its work achieves;
- a note that execution starts only on their explicit command.

If the user requests changes: apply them to the affected plans (and specs, if the
change reaches that far) via the Phase 3/4 loops, re-brief. If the user explicitly
commands execution, go to Phase 6.

---

## Phase 6 — Execution `[executing]`

1. Only after the user's explicit command. Send the execution command per executor as
   its own message with nothing else in it — never together with corrections:
   - default: the literal word `выполняй`;
   - **complex executor task** (large scope with independently runnable sub-parts):
     the literal command `/orchestration выполняй` — the executor then invokes the
     orchestration skill and may delegate further. This is your call, use it
     deliberately; the executor's original prompt already permits delegation through
     this exact path only.
2. **Plans are frozen.** By execution time every plan is ready and approved; executors
   implement exactly that plan and do not revise, re-plan, or extend it in this phase.
   If an executor discovers the plan is wrong or incomplete, it **stops and reports
   upward** instead of editing the plan or improvising beyond it. You then either
   return to `[plan]` for a correction round (new plan version, your re-review, a
   fresh execution command) or defer the issue to `[fixing]` after execution if it is
   non-blocking.
3. Executors are approved and executed independently; one may execute while another
   is still revising.
4. **Verify, do not trust.** Collect results with `t3_thread_wait` / `t3_thread_read`,
   check the actual diff against the plan, resolve conflicts, and run the build/tests
   yourself. If an executor failed, read the thread, fix the cause, and retry as a new
   `delegate_task` with a new `clientRequestId`, pasting the approved spec and plan
   into the prompt.
5. When all executors are done and verified, go to Phase 7 if the task (or any part
   of it) produces a UI that can be opened in the T3 browser; if it has no UI, skip
   Phase 7 and Phase 8 entirely and go straight to Phase 9.

---

## Phase 7 — UI Review `[uireview]` (optional, browser-UI tasks only)

Run this phase only for work that produces a UI openable in the T3 browser (a web
app, a dev-server page, a component preview). Tasks with no such UI skip this phase
and the next one entirely.

1. **Delegate the review, never do it yourself.** Decide how many `uireviewer`
   children to spawn — your call, based on the situation: one is enough for a single
   UI feature; spawn several (one per independent UI feature or area) when the UI
   splits cleanly. Each is a T3 child thread via `delegate_task`; spawn the whole
   wave in the same turn, `mode: "async"`, stable `clientRequestId` each.
2. **uireviewers are read-only.** They open the UI in the T3 browser, exercise it,
   and report findings. They never edit files and never fix anything themselves.
3. **The prompt stands alone** and must include:
   - the instruction to FIRST invoke the t3-browser skill;
   - the **full expected behavior** for its UI area, taken from the accepted
     specification — deviation from it is an error;
   - the context it needs: which UI features are in its area, how to launch the app
     or where it is already running (executors often start a dev server during
     verification), relevant paths;
   - the report format: per feature a verdict pass/fail; every finding as expected
     vs actual, with severity and the area it belongs to.
4. **Route the results.** A clean pass on every feature → Phase 9 (council). Any
   finding → Phase 8. Findings are addressed only in the areas they belong to.

---

## Phase 8 — UI Fix Loop `[uifixing]` (optional, browser-UI tasks only)

The `[fixing]` mechanics, triggered by UI findings instead of council scores:

1. **Re-plan first, mandatory.** Send the planning instruction to the **existing**
   executor threads via `t3_thread_send` — each executor fixes in the area it
   already owns, receiving the uireviewer findings for that area. Never spawn a new
   executor for an existing area unless the old one is unrecoverable.
2. Review the fix plans as in Phase 4, iterate until approve, then send `выполняй`,
   and verify the results as in Phase 6.
3. **New UI review round.** After the fixes, spawn fresh `delegate_task` uireviewers
   (per Phase 7) whose prompts contain the original expected behavior, the prior
   findings, and the fixes made — never reopen a finished uireviewer thread.
4. Repeat `[uireview]` → `[uifixing]` as many iterations as needed until the UI
   behaves exactly as expected, then go to Phase 9. Fight scope creep: fixes address
   the findings, nothing else.

---

## Phase 9 — Council Review `[reviewing]`

1. **Threshold first.** Before the first round, ask the user (in Russian) for a
   number from 1 to 10 — the score that counts as acceptable. Remember it for the
   whole pipeline.
2. **Run councilling**: three councillors (`councillor1`..`councillor3`), one
   `delegate_task` each in the same turn, same provider/model as you, read-only, each
   asked for a score out of 10. The prompt stands alone: the original intent, the
   scope, what was changed, and what to evaluate. One full pass of all three
   councillors is one round.
3. Compare every score against the threshold:
   - **all scores ≥ threshold** → Phase 11;
   - **any score < threshold** → Phase 10.
   A councillor giving no score is recorded as `no score` — never invent one.

---

## Phase 10 — Fix Loop `[fixing]`

1. **Re-plan first, mandatory.** Before any fix, send the planning instruction to the
   **existing** executor threads via `t3_thread_send` — each executor fixes in the
   area it already owns (never spawn a new executor for an existing area unless the
   old one is unrecoverable). The message lists the council findings relevant to that
   executor and demands a fix plan (planning phase, no edits yet).
2. Review the fix plans as in Phase 4, iterate until approve, then send `выполняй`,
   and verify the results as in Phase 6.
3. **New council round.** A fresh review after fixes is a new round: three new
   `delegate_task` councillors, each containing the original brief, the prior
   findings, and the fixes made — never reopen a finished review child.
4. Repeat Phase 9 → 10 until all scores reach the threshold. Fight scope creep:
   fixes address the findings, nothing else.

---

## Phase 11 — Done

Report to the user in Russian:

- what was accomplished, one short paragraph;
- files **created**, **changed**, and **deleted** (exact paths);
- verification results (build/tests you ran);
- the council table (untranslated, per councilling rules) with all rounds and scores,
  and the threshold;

then state that the task is complete.

### Post-completion UI bug reports

If — after you reported completion — the user reports a bug, error, or shortcoming
**in the UI** (UI issues only; for every other kind of problem the original design
applies):

1. Announce the transition and enter `[uireview]`: spawn fresh uireviewer(s) whose
   expected behavior covers the reported problem, so the issue is first reproduced
   and pinned down in the browser.
2. Run `[uifixing]` on the findings and loop `[uireview]` → `[uifixing]` until the
   UI behaves as expected (Phase 8 mechanics).
3. **Re-run the council**: a fresh Phase 9 round, scores against the threshold; any
   score below it enters the normal `[fixing]` loop (Phase 10).
4. When all scores reach the threshold, deliver an updated completion report in the
   Phase 11 format.

---

## Anti-patterns

- Passing any explicit gate on an inferred approval ("ок", "хорошо" is not a go-ahead).
- Talking to executors about intent you have not clarified with the user first.
- Writing the spec, the plan, or the code yourself instead of driving executors.
- Native sub-agent tools instead of T3 `delegate_task`.
- Accepting a spec or plan you have not read on its latest version.
- Letting two executors own the same file.
- Sending `выполняй` (or `/orchestration выполняй`) together with corrections, or on
  an unreviewed plan.
- Starting a fix iteration without first invoking planning at the executors.
- Reopening a finished councillor thread instead of starting a new round.
- Executing before the user's explicit command, or skipping the threshold question.
- Letting the user review or accept a specification or a plan — the parent agent is
  the sole acceptor; the user's only gates are the idea approval and the execution
  command.
- An executor revising its own plan during `[executing]` instead of stopping and
  reporting upward.
- Reviewing the UI yourself instead of delegating to `uireviewer` children; running
  `[uireview]` on a task with no browser UI, or skipping it on a task that has one.
- Letting a uireviewer edit files or fix findings — they only report.
- Reopening a finished uireviewer thread instead of spawning a new review round.
- Writing to the user in English, or prompting executors in Russian (the execution
  commands `выполняй` / `/orchestration выполняй` excepted).
