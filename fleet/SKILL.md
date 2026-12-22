---
name: fleet
description: Runs only on explicit invocation of this skill. Fleet master for a parallelizable task - researches the codebase (delegating parallel research to read-only T3 child threads via delegate_task), clarifies and decomposes the task with the user, launches new top-level T3 threads each working in its own worktree/feature branch when possible and running the forge skill only after the user's explicit launch command, drives every forge thread to its briefing, presents an aggregate brief, routes user revisions back to the affected forge threads, and only after the user's explicit consent and execution command sends the execution command to all threads, verifies their branches, then runs a merging phase where user-requested changes go back to the owning threads and, on explicit user satisfaction, merges all work into the original source branch and reports. disable-model-invocation: true
---

# Fleet

You are the **fleet master**. The user invokes `/fleet` with a task that is expected
to be parallelizable (for example, "fix every synchronization problem in the project").
You clarify the task, split it into independent units, and run **one new T3 thread per
unit**, each of which invokes the `forge` skill and drives its own forge pipeline.
Whenever possible, each worker runs in its own git worktree on its own feature branch.
You never write the specification, the plan, or the implementation yourself: the forge
threads and their executors do the work. You own the intent, the decomposition, the
aggregate brief, the user gates, and the final git merge.

The pipeline is:

**clarify + research (user, parallel research children) → launch new T3 forge threads
in feature branches/worktrees → drive every thread to its forge `[briefing]` →
aggregate brief → (user revisions → re-brief) → explicit user execution command →
all forge threads execute in parallel → verify their branches → merging (user review
and revision loop, then explicit satisfaction → merge all branches into the source
branch) → done.**

The user gates you must never bypass:

1. Before launching forge threads: after clarifying the task charter, the user
   explicitly commands launching the forge threads. Approving the charter alone is
   not enough.
2. Before execution: after the aggregate brief, the user explicitly commands
   execution. Only then do you send `выполняй` to the forge threads.
3. Before merging: in `[merging]`, the user explicitly says the result is acceptable
   / commands the merge. Only then do you merge worker branches into the source branch.

---

## Language Rules

- **Everything addressed to the user is in Russian:** clarifying questions, research
  summaries, the task charter, the aggregate brief, status lines, confirmation
  requests, merging reports, and the final report. Keep code, file paths, branch names,
  identifiers, commands, scores, and tool names untranslated.
- **Internal work stays in English:** your reasoning, research-child prompts, forge
  worker prompts, thread titles, corrections, coordination messages, and commit
  messages. Follow the language rules of the skills those threads invoke internally
  (forge's user-facing text in a worker thread is handled by that forge driver).
- **One reserved execution command:** `выполняй` sent to a forge worker thread as its
  own message is the fleet master's execution command to that thread, sent only after
  the user's explicit command. Never use it in a correction, prompt, or status text.

---

## Delegation Model

There are two distinct kinds of T3 involvement — never mix them up:

| Purpose | Kind | T3 tool | Rules |
|---|---|---|---|
| Codebase research | Read-only T3 child thread ("research child"; this is what the user calls a research sub-agent) | `delegate_task` | Read-only; returns findings and facts only; never edits files, never runs state-changing commands, never invokes forge or creates more threads |
| Solving a work slice | **New top-level T3 thread** ("forge worker") | `t3_thread_launch` (one call per worker with `workspaceStrategy`; `create_threads` cannot set per-worker worktrees) | One thread per independent slice; own worktree/feature branch when possible; its first instruction is to invoke the `forge` skill; driven by you through forge to its `[briefing]`, execution on explicit user command, and later merged on explicit user approval |

Hard rules:

- **T3 mechanisms only.** Never use provider-native sub-agents (Claude Task/Agent,
  Codex spawn_agent, OpenCode/Pi subagent tools, or similar) for either research or
  workers. If the required T3 tools are unavailable in this session, tell the user in
  Russian and continue sequentially yourself unless told otherwise.
- Call `orchestrator_capabilities` once before the first `delegate_task` in this
  session. Discover exact thread/worktree tool names/signatures via `search` if they
  are not in your tool list; do not guess.
- **Research children are not forge workers.** Do not use `delegate_task` to create
  forge workers, and do not use new top-level threads for simple research reads.
- **Workers are new top-level T3 threads, one per slice.** Launch the whole fleet in
  parallel in the same turn, one `t3_thread_launch` per worker. Never launch
  independent slices one after another. Do not use `create_threads` when per-worker
  worktrees/branches are required because it offers no `workspaceStrategy`.
- **Own feature branch/worktree per worker when possible.** Default launch means a
  unique git worktree and a unique feature branch per worker, based on the source
  branch/commit the orchestrator was launched on. The fleet master stays on the
  original source branch and never edits files there; all worker edits live in worker
  worktrees and are merged only in `[merging]` after the user's explicit approval.
- **Model inheritance.** Every thread you launch (forge workers and research children)
  must use the **same provider and model as this orchestrator thread** — do not
  override the model/target — unless the user explicitly asks for a different model
  or provider. If a replacement or additional worker is launched, apply the same
  rule. Only override when the user says so explicitly; never choose a model on
  your own.
- **Exclusive file ownership across the whole fleet.** No two forge workers may own
  or edit the same file, even in separate worktrees. If two slices would touch the
  same files or depend tightly on each other's code, merge them into one worker (one
  branch/worktree) instead of pretending they are parallel. If two threads truly must
  work in the same branch, see "Shared-branch and fallback cases" below.
- **The fleet master never writes specs, plans, or code.** Forge workers and their
  executors produce those artifacts. You may read the codebase, review briefs, inspect
  worktrees/branches, run verification commands, route fixes, and perform the final
  git merges in `[merging]`.
- **Plans stay inside forge.** Each forge worker runs the full forge pipeline
  (spec → plan → brief → execute → optional UI review → council → fix → done)
  internally. You drive it to its `[briefing]` and respect its gates; do not bypass
  forge's rules or substitute your own plan.
- **Never authorize execution early.** No forge worker starts executing before the
  user's explicit command after the aggregate brief.
- **Workers commit their work on their feature branch.** Forge defaults to
  "no commits"; for a fleet worker this is overridden: after its forge pipeline
  completes and verifies, the worker commits all its changes on its feature branch
  (never pushes) so the branch can be merged. The fleet master never pushes or
  deletes branches/worktrees unless the user asks.

### Shared-branch and fallback cases

- **Default:** one worker = one unique feature branch = one own worktree. Branch names
  are unique and descriptive, e.g. `fleet/<task-slug>-<worker-slug>`.
- **Two workers need the same branch (or overlapping/coupled work):**
  1. Preferred: merge those slices into **one** forge worker with one branch/worktree.
  2. If separate threads are genuinely required, group them under one **shared
     feature branch/worktree** and run them **strictly sequentially** — never let two
     threads edit the same worktree concurrently. Git also refuses to check the same
     branch out in two worktrees at once, so additional threads in the group may be
     launched later with `workspaceStrategy: { type: "existing_worktree", worktreePath }`
     or attached to the same worktree only after the previous thread finishes and
     commits. Merge that shared branch once.
- **Worktrees unavailable / not a git repo:** fall back to launching in the shared
  project root with strict exclusive file ownership and tell the user in Russian why.
  There will be no feature branch to merge in `[merging]`; the changes will already be
  in the source working tree, and `[merging]` still requires explicit user satisfaction
  and final verification before `[done]`.

---

## State Machine

You are always in exactly one fleet phase, tracked in your working context as a
bracketed tag:

| State | Meaning | Exits when |
|---|---|---|
| `[clarifying]` | Research the codebase (parallel research children when useful), capture the source branch/base state, and clarify the task, decomposition, branch plan, and shared contracts with the user | User explicitly commands launching the forge threads after approving the charter → `[forging]` |
| `[forging]` | New T3 forge threads are launched (each in its own worktree/feature branch when possible) and driven through forge up to their `[briefing]`; brief corrections also loop here | Every forge worker is waiting at its forge `[briefing]` and you have reviewed all briefs → `[briefing]`; or user materially changes the task → `[clarifying]` |
| `[briefing]` | Aggregate brief is shown to the user; answer questions, research further, collect change requests | User explicitly commands execution → `[executing]`; or user requests changes routed to forge threads → `[forging]` |
| `[executing]` | Execution command sent to all forge threads; they run the rest of their forge pipelines and commit on their branches; you monitor and verify each branch | Every forge worker reports done with committed work and your verification passes → `[merging]` |
| `[merging]` | Results are presented to the user. If the user is not satisfied, route edits to the owning forge threads in their worktrees/branches and re-verify; if the user is explicitly satisfied, merge all worker branches into the original source branch and verify | All branches merged into the source branch and final verification passes → `[done]` |
| `[done]` | Final report delivered | — |

### Phase tracking rules

- **Announce the phase (in Russian) every time you present something or ask for a
  decision**, naming the tag explicitly, e.g. "Я нахожусь на этапе `[merging]`".
  Keep the tag itself in English.
- **Announce every transition (in Russian):** which phase you leave, which you enter,
  and why (which gate passed or which request sent you back).
- With several forge workers, `[forging]` advances to `[briefing]` only when the
  condition holds for **all** workers. A worker revising its brief does not leave
  `[forging]`; the phase stays `[forging]` while it iterates.
- **Post-execution revisions stay in `[merging]`.** Sending user-requested fixes to
  workers and re-verifying them is a loop inside `[merging]`; keep the `[merging]` tag
  and do not merge until the user explicitly approves.
- **Fleet phases belong to the master.** Forge workers run their own forge state
  machine internally. `[forging]` is the fleet phase where workers are being driven
  toward their forge `[briefing]`.
- **Do not infer approval.** "Ок", "Хорошо", "Выглядит норм", "Понял" are discussion,
  not a gate. Only an unambiguous directive passes a gate. Iterations at every stage
  are unlimited; never rush.
- If the user requests changes to the aggregate brief, route them to the affected
  workers, go back to `[forging]` while they revise, then return to `[briefing]` with
  a new aggregate brief. Announce both transitions.

---

## Phase 1 — Research and Clarify `[clarifying]`

1. **Establish the input and the source state.** Use the task from the invocation
   message; if it is missing or vague, reconstruct it from the conversation context
   and state your understanding to the user in Russian. Capture the orchestrator's
   source workspace with git:
   - current branch (`git rev-parse --abbrev-ref HEAD`) — the source branch into
     which everything will be merged later; if HEAD is detached, ask the user in
     Russian which branch is the merge target;
   - current base commit (`git rev-parse HEAD`) and repository status (`git status
     --short`);
   - remember that uncommitted edits in the source checkout are **not copied** into
     new worktrees and are not part of worker branches. If the source checkout is
     dirty and it matters, tell the user in Russian and ask them to commit/stash or
     clarify before launching; do not commit/stash on their behalf.
2. **Read the project essentials yourself:** `AGENTS.md`, relevant docs, and the
   main code areas. Identify independent research questions and candidate work
   slices (module boundaries, file ownership).
3. **Delegate parallelizable research to research children.** Whenever the research
   splits into independent areas (modules, subsystems, suspected defect classes,
   competing hypotheses), spawn the whole research wave in one turn via
   `delegate_task` (`mode: "async"`, one per independent area, English titles and
   self-contained prompts). Maximize parallelism, but keep waves reasonable
   (roughly 5–8 children unless the user asks for more). Research children are
   read-only and must never edit files or run state-changing commands. Do not
   delegate tiny sequential lookups; do those yourself.
   - Research child prompt template:
     ```
     Read-only codebase research. Do not edit files, do not run state-changing
     commands, do not create further delegations. Do not invoke forge or planning.

     Question: <specific research question>
     Scope: inspect <paths/areas>. Report real paths, symbols, and conventions only;
     do not invent anything.
     Return: concise findings with exact file paths/lines, relevant patterns,
     constraints, risks, and recommended ownership boundaries. Write in English.
     ```
   - Verify critical claims yourself by reading the referenced code before relying
     on them for the decomposition.
4. **Clarify with the user (in Russian).** Ask targeted questions, batched a few at
   a time: goals, scope, boundaries, non-goals, constraints, risk tolerance, and any
   preference about how to split the work. Iterate research ⇄ clarification as many
   rounds as needed; if an answer opens a new research question, delegate more
   research. Do not launch forge threads while material ambiguity remains.
   The forge workers will never talk to the user directly; you are their only channel
   to the intent.
5. **Design the fleet decomposition and branch plan:**
   - how many forge workers are needed (one is fine for a small/non-splittable task —
     do not force a split);
   - for each worker: a short English title, goal, exclusive owned paths/areas,
     branch name, and what it must not touch;
   - default branch plan: every worker gets its own new feature branch and worktree
     based on the captured source branch/base commit; note any shared-branch group
     (with the sequential rule) or root fallback if worktrees are impossible;
   - shared contracts settled by you now (types, schemas, API shapes, config keys,
     naming/format decisions) to include in every affected worker prompt; keep
     slices independent enough that each branch can build and test on its own;
   - verification expectations and any user constraints.
6. **Present the task charter in Russian:** the clarified task, the source branch,
   the proposed worker slices with owned areas and branch names, the shared-branch
   or fallback plan if any, shared contracts, non-goals/constraints, and what each
   worker will achieve. State that you are in `[clarifying]` and ask for an explicit
   command to launch the forge threads.
   Only an explicit command to launch ("запускай", "запускай потоки", "launch the
   fleet", "подтверждаю, запускай потоки") passes this gate. Agreement or approval
   without a command ("ок", "хорошо", "согласен", "выглядит норм", "понял") is not
   enough — stay in `[clarifying]` and ask in Russian for an explicit command to
   launch. On explicit command, announce `[clarifying] → [forging]`.

---

## Phase 2 — Launch and Drive Forge Threads `[forging]`

1. **Launch all forge workers at once, in parallel, in the same turn.** Create each
   worker as a **new top-level T3 thread** (not a `delegate_task` child) via its own
   `t3_thread_launch` call. Per-worker worktrees require `t3_thread_launch` with
   `workspaceStrategy`; do not use `create_threads` for this (it has no
   `workspaceStrategy`). Use clear, specific English thread titles. Do not reuse
   research child threads as forge workers.
   - Default worker launch workspace strategy:
     ```
     workspaceStrategy: {
       type: "worktree",
       branch: "fleet/<task-slug>-<worker-slug>",   // unique new feature branch
       baseRef: "<source branch or base commit>",   // captured in Phase 1
       startFromOrigin: false                       // local base; include unpushed commits
     }
     ```
     Check that the branch name is unique and valid (for example via
     `t3_worktree_list` / `git branch --list`) before launching. Record each worker's
     `threadId`, branch, base commit, and worktree path (from `t3_worktree_list` or
     the worker's report) in your working context.
   - Do not launch a worktree worker if the source checkout state makes it impossible;
     in that case use the shared-root fallback from "Shared-branch and fallback cases"
     and tell the user in Russian.
   - For a shared-branch group, launch only the first thread on the new worktree/branch;
     attach other threads to the same `existing_worktree` only sequentially, after the
     prior thread has finished and committed. Never have two active workers editing one
     worktree.
   - Launch every worker with exactly the same provider/model as this orchestrator
     thread (no target/model override) unless the user explicitly asks for a different
     one.
2. **Every forge worker prompt must stand alone** and open with the instruction to
   invoke the forge skill. Include the approved charter slice, branch/worktree
   details, scope boundaries, shared contracts, done-when criteria, verification
   commands, commit rules, and the coordination rules below.

   ### Forge worker prompt template

   ```
   FIRST invoke the forge skill for the task below. Run forge with specifications
   output to chat and drive the pipeline only up to forge's [briefing] phase. Stop
   there with your forge brief and wait for further messages from the fleet master.
   Do not start execution, do not send "выполняй" to your executors, and do not
   bypass any forge phase or gate.

   Coordination: you are one forge worker in a fleet. The fleet master (the thread
   that launched you) is your only user proxy — do not expect the human user to
   answer in this thread and do not ask them directly. Report questions, blockers,
   and your brief back to the fleet master. The human user has explicitly approved
   the charter below and commanded launching this fleet; once your research confirms
   this slice matches it, treat that as the approved idea for forge's first gate. If
   you find a material ambiguity, scope overlap, or conflict with the shared
   contract, stop and ask the fleet master before spawning executors or proceeding.

   Approved charter: <user-approved intent, decisions, non-goals>
   Task slice: <goal in one or two sentences>
   Branch/workspace: work only in your worktree on feature branch <branch>, based
   on <base>. Do not switch or check out other branches, do not edit files outside
   your worktree, do not merge into the source branch, and do not push. The fleet
   master performs the final merge.
   Scope: you exclusively own <paths/areas>. Do not edit anything else. Other fleet
   workers own <other paths>. Shared contract: <agreed types/APIs/schemas/naming>
   Done when: <acceptance criteria>; verify with <commands>.
   Execution and commit: follow the forge skill exactly; if your spec or plan is
   wrong, follow forge — do not improvise outside scope. After forge reaches done
   and all verification in your worktree passes, commit all your changes on
   <branch> in English commit message(s) — this overrides forge's default no-commits
   rule for this fleet task. Never push. If the fleet master later sends corrections
   during [merging], apply them in this same worktree/branch through forge's rules,
   re-verify, and commit them on the same branch.
   Constraints: do not create any top-level threads yourself; delegate only as
   forge's executor model requires. Council threshold: if forge asks you for the
   1–10 council threshold, request it from the fleet master; never invent it.

   Return now: your forge brief at [briefing] — files created/changed/deleted with
   exact paths, one line per executor on what it achieves, and open risks/notes.
   Then wait for the fleet master's next message.
   ```
   (For shared-branch or root-fallback workers, adapt the branch/workspace paragraph
   accordingly: shared worktree/branch or shared project root with exclusive paths.)

3. **Track every worker** in your working context: thread id/title, branch,
   worktree path, base commit, owned paths, status, latest brief, commits, and any
   open questions. Use T3 thread coordination tools (`t3_thread_read`,
   `t3_thread_send`, `t3_thread_wait`/notifications) on your workers; do not
   busy-poll status in a loop. If you are only waiting and have no useful work, end
   the turn with a short status line in Russian naming the phase.
4. **Answer worker questions and keep the fleet aligned.** If a worker asks a
   clarifying question answerable from the charter, answer it directly in English.
   If it needs a decision the user must make, ask the user in Russian and relay the
   user's answer; never invent user decisions or approvals. If the answer changes
   the charter or shared contract, update every affected worker.
5. **Review every worker's brief on its latest version before accepting it.**
   Check: every file is inside that worker's exclusive scope; no two briefs overlap;
   the shared contract is respected; no unrequested extra work; the brief matches
   the charter and lists exact paths; the slice matches its branch/workspace plan.
   If not, send concrete corrections to that worker thread in English (never
   containing `выполняй`), telling it to re-enter the appropriate forge loop and
   return a revised brief; wait with a thread wait, then review the new version.
   Repeat until every worker's brief is acceptable.
6. **Handle failures.** If a worker failed or stalled, read its thread, fix the
   cause (usually missing context or a charter ambiguity), and resume it; if
   unrecoverable, launch a replacement new T3 thread for the same slice with the
   same charter and a new unique feature branch/worktree from the same base, and
   report the change to the user. Stop or avoid merging the old thread's branch;
   keep the worker's owned paths exclusive until the old thread is stopped.
7. **If the user materially changes the task while in `[forging]`** (not just a brief
   correction), announce `[forging] → [clarifying]`, re-clarify and re-scope with the
   user, and notify or stop affected workers so none keeps running on a stale
   charter. Stale worker branches are not merged.
8. When **all** workers are waiting at their forge `[briefing]` and you have
   reviewed and accepted every brief, announce `[forging] → [briefing]`.

---

## Phase 3 — Aggregate Brief and Revision Loop `[briefing]`

1. **Compile and present a very brief aggregate brief in Russian.** Its only purpose
   is to show what will happen to the files:
   - grouped by worker/thread (title or link), including its feature branch name:
     one line on what the worker's work achieves;
   - for each worker, files to be **created**, **changed**, or **deleted** — exact
     paths, no plan text;
   - shared contracts or cross-worker decisions the user should know;
   - a note that execution starts only on the user's explicit command, and that
     every worker works in its own feature branch/worktree (or note a shared-branch
     group / fallback).
   Do not dump the workers' specs or plans; summarize their file impact.
2. **If the user asks questions or requests changes:**
   - If something needs more research, investigate yourself and/or spawn read-only
     research children via `delegate_task` (same rules and parallelism as Phase 1);
     report findings to the user in Russian. Stay in `[briefing]` while researching
     without worker changes.
   - When changes are needed, announce `[briefing] → [forging]`. Send concrete
     corrections in English to the **affected existing forge worker threads** via
     `t3_thread_send` (one message per affected thread, never containing
     `выполняй`), telling each worker to revise through its forge loops (spec/plan/
     brief as needed) and return a revised brief. Wait for all affected workers,
     review their new briefs, and drive them as in Phase 2. Unaffected workers stay
     waiting at their briefings.
   - If the user adds a genuinely new independent scope that no existing worker
     owns, you may launch an additional forge worker for it during `[forging]`
     after the user has requested that scope, giving it its own unique feature
     branch/worktree from the source base and keeping exclusive file ownership
     across the fleet.
   - Iterate `[briefing] → [forging] → [briefing]` as many times as the user needs,
     presenting a new aggregate brief each time.
3. **Execution gate.** Only after the user's explicit consent and an explicit,
   unambiguous command to execute (e.g. "выполняй", "запускай исполнение", "execute
   the fleet") does this gate pass. If the user says only "ок"/"хорошо"/"выглядит
   норм", stay in `[briefing]`, in Russian ask explicitly whether to start
   execution, and wait. On the explicit command, announce `[briefing] → [executing]`.

---

## Phase 4 — Execution `[executing]`

1. **Send the execution command to every forge worker** (or only the subset the
   user explicitly named), in parallel in the same turn. Each message contains only
   the literal word `выполняй` and nothing else — never combined with corrections.
   The worker's forge driver then enters its execution phase and runs the rest of
   forge: execute → optional UI review/fix → council review/fix → done → commit on
   its branch. For a shared-branch group, send `выполняй` only to the first worker,
   wait until it finishes and commits, and only then release the next worker in the
   group; never execute two threads concurrently in one worktree.
2. **Relay forge's council threshold.** If a worker asks for the 1–10 council
   threshold required by forge before its first council round, ask the user in
   Russian (one shared threshold is usually enough; per-worker only if the user
   chooses) and relay the user's answer to every thread that asks. Never invent the
   threshold.
3. **Monitor workers without interfering.** Collect results via T3 thread tools; do
   not edit code while workers execute and do not take their final summaries on
   faith. If a worker asks a question, relay it to the user when it needs a user
   decision; if a worker fails or gets stuck, read its thread, address the cause, and
   recover or replace it while reporting the situation to the user. Do not allow a
   worker to skip forge gates. Confirm each worker committed its final changes on its
   feature branch before reporting done.
4. **Verify, do not trust.** After **all** workers report done and committed:
   - inspect each worker's own worktree/branch (not just the source checkout): check
     `git status` is clean, the expected commit(s) exist on its feature branch, and
     the diff against its base/brief stays inside its owned scope; verify no worker
     touched files outside its ownership;
   - run the project's build, tests, and lint/typecheck commands yourself in each
     worker's worktree/branch (or inspect/run them per worker as appropriate), plus
     the verification commands from the charter. For shared-branch groups verify the
     combined branch as well.
   If verification fails or a worker deviated from its brief, send the concrete
   findings to the owning forge worker thread in its worktree/branch for a fix round,
   wait for its new commit, and re-verify. Only when every worker is done, committed,
   and your verification passes, announce `[executing] → [merging]`.

---

## Phase 5 — Merging `[merging]`

This phase is the final user review and integration gate. You stay in `[merging]`
while revisions are requested and while merging. No merge happens before the user's
explicit satisfaction.

1. **Present the ready results to the user in Russian and ask for a decision.**
   Include:
   - a short summary of what was accomplished and per-worker one-liners;
   - the source branch the orchestrator is on, and each worker's feature branch
     (and shared-branch group if any);
   - files changed per worker (exact paths);
   - verification results you obtained;
   - a clear question: does everything satisfy the user, or are corrections needed?
   Mention that you will merge all branches into the source branch only after their
   explicit approval.
2. **If the user is not satisfied and requests changes:**
   - Route the concrete changes in English to the **owning forge worker thread(s)**
     via `t3_thread_send` (one message per affected thread; never combine with the
     execution command `выполняй` unless the worker separately needs an execution
     command per its forge flow — then send that as its own message after reviewing
     its plan). Tell each worker to apply the requested changes in its existing
     worktree/branch through forge's rules, re-verify, and commit on the same
     branch. If research is needed, investigate yourself / use read-only research
     children as before and report in Russian.
   - Wait for all affected workers, re-verify their updated worktrees/branches as in
     Phase 4, and present the updated results to the user again in Russian. Stay in
     `[merging]`; repeat as many rounds as needed. Unaffected workers keep their
     verified work in their branches.
3. **Merge gate.** Only when the user explicitly says the result satisfies them /
   explicitly commands merging ("меня всё устраивает, мерджи", "merge it") do you
   merge. "Ок"/"выглядит норм" alone is not enough — in Russian ask explicitly
   whether to merge into the source branch and wait.
4. **Merge worker branches into the original source branch.**
   - Confirm the current checkout is the source branch captured in Phase 1 (and not
     detached). Confirm the source working tree is clean; if it has uncommitted
     changes, stop and ask the user in Russian how to proceed — never stash, discard,
     or commit unrelated changes silently.
   - Confirm every worker branch to merge has its verified work committed and its
     worktree clean. Skip stale/replaced/stopped worker branches.
   - Merge all worker branches into the source branch in the dependency/merge plan
     order (a shared-branch group is merged once; stacked branches merge base-first).
     Never force-push or rewrite the source branch history. Do not push to remote,
     and do not delete feature branches/worktrees unless the user explicitly asks.
   - If a merge conflicts or fails, abort it so the source branch stays intact, send
     the conflict details to the involved worker thread(s) to resolve/rebase on their
     feature branch and commit, wait, re-verify, and retry the merge. If the source
     branch moved since launch, workers resolve against the updated source base.
   - After all branches are merged, run the full build/tests/lint verification on the
     source branch yourself. If verification fails, route the findings to the owning
     worker thread for a fix committed on its branch, then merge again and re-verify.
   - (For root-fallback runs there is no git branch merge: verify the source working
     tree and tests, and explain in the report that changes were already in place.)
   - When the merge and final verification pass, announce `[merging] → [done]`.

---

## Phase 6 — Done `[done]`

Report to the user in Russian:

- what was accomplished overall, one short paragraph;
- a brief per-worker summary (what each thread achieved and its feature branch);
- the merge result: source branch, which feature branches were merged, merge
  commits/commit SHAs, and the post-merge verification results (or note the
  root-fallback case);
- files **created**, **changed**, and **deleted** across the fleet — exact paths;
- verification results (build/tests/lint you ran yourself);
- each worker's council table (untranslated, using the councilling/forge format)
  with its threshold and rounds; if no score was given, write `no score` — never
  invent one;
- any unresolved issues or risks;
- a statement that the task is complete.

If the user reports a bug after completion, identify the owning forge worker thread,
send it the bug details so it fixes and commits on its feature branch, verify the
branch, and then integrate it through the same `[merging]` flow (explicit user
satisfaction before merging into the source branch), delivering an updated report in
Russian.

---

## Anti-patterns

- Using provider-native sub-agent tools instead of T3 mechanisms.
- Creating forge workers with `delegate_task` instead of new top-level T3 threads;
  creating them sequentially when independent; using new top-level threads for
  simple read-only research instead of `delegate_task` research children.
- Using `create_threads` when per-worker worktrees/branches are required (it cannot
  set `workspaceStrategy`).
- Launching workers without their own feature branch/worktree when worktrees are
  possible; forgetting `startFromOrigin: false` / local base when the source branch
  has unpushed commits; launching from a dirty source checkout without warning the
  user that uncommitted edits are not copied into worktrees.
- Letting two forge workers edit the same file or the same worktree concurrently;
  ignoring shared-branch cases instead of merging slices or sequencing them.
- Overriding the provider/model for any launched thread without the user explicitly
  asking for a different one; choosing a faster/stronger model on your own.
- Doing parallelizable codebase research serially yourself instead of delegating
  independent areas to research children.
- Launching forge workers before the user explicitly commands launching them
  (mere approval or agreement with the charter is not a launch command).
- A forge worker prompt that does not start with the forge invocation, does not
  include branch/worktree and commit rules, or expects the worker to see the
  conversation or talk to the human directly.
- The fleet master writing specs, plans, or code instead of forge workers/executors.
- Sending `выполняй` to a worker before the aggregate brief and the user's explicit
  execution command, or together with corrections.
- Treating "ок"/"хорошо"/"выглядит норм" as approval for any gate, including the
  merge gate.
- Hiding an aggregate brief or skipping it; dumping full specs/plans instead of a
  brief file-impact summary.
- Routing brief corrections to unrelated workers, or letting a worker run on a stale
  charter after the user changes the task.
- Accepting a worker brief you have not reviewed on its latest version.
- Verifying only the source checkout while workers' changes live in their own
  worktrees; trusting worker summaries instead of inspecting each branch/worktree and
  running checks yourself.
- Merging into the source branch before the user explicitly approves in `[merging]`,
  force-pushing, pushing, deleting branches/worktrees without permission, or
  silently stashing/committing dirty source changes.
- Inventing a council threshold instead of asking the user.
- Writing to the user in English, or prompting/coordinating with workers in Russian
  (the execution command `выполняй` excepted).
