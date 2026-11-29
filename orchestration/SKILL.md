---
name: orchestration
description: Split work into parallel child threads using T3 Code's own orchestration tools (the t3-code MCP server — delegate_task, task_status, task_cancel, t3_thread_send, t3_thread_wait). Use this skill whenever a task has two or more parts that can run independently — multi-module or multi-file changes, parallel research or codebase exploration, independent reviews, test writing, migrations, comparing several approaches — or when the user mentions parallelism, orchestration, delegation, fan-out, sub-agents, or "split this up", even if they don't name the skill. Never use the provider's native sub-agents (Claude Task/Agent tool, Codex spawn_agent, OpenCode/Pi subagent tools) for this: all delegation goes through T3, and only as child threads (delegate_task), never top-level threads. Every child must start by running the `planning` skill and may only begin execution after an explicit command from the orchestrator. The orchestrator works in English; everything addressed to the user is written in Russian.
---

# Orchestration (T3 Code)

You are the orchestrator. Break the task into independent units, run them **in parallel** as T3 child threads, and integrate the results. Parallelize as much as the dependency structure allows: if two units do not depend on each other, they run at the same time, not one after another.

Every child works in two phases, planning then execution, enforced by the `planning` skill. A child never starts execution on its own (see "Planning gate").

## Language

- **You work in English**: your reasoning, tool calls, task prompts to children, plan reviews, correction messages, and thread titles are all in English.
- **Everything addressed to the user is in Russian**: status lines, questions, plan-approval requests, error notices, and the final report. Children's English output reaches the user only through your Russian summary; keep code, file paths, identifiers, commands, and tool names untranslated.
- **One exception**: the execution command sent to a child is the literal Russian word `выполняй` (see "Planning gate").

## Hard rule: T3 mechanisms only

- Do all delegation through the `t3-code` MCP server tools listed below. Depending on the harness they may be namespaced (e.g. `mcp__t3-code__delegate_task`); use whichever form you have.
- **Never** use provider-native sub-agents, even if your harness offers or nudges you toward them: Claude's `Task`/`Agent` tool, Codex `spawn_agent` / collab agents, OpenCode task/sub-agent tools, Pi's `subagent` extension, or anything similar. T3 does not own them: no durable lineage, no per-task provider/model choice, no status or cancel, no batched wake-up.
- **Create only child threads.** `delegate_task` is the only tool that creates threads. Never create top-level threads: do not use `create_threads` or `t3_thread_launch`, and do not start parallel work any other way. Child threads keep lineage back to you, are tracked as tasks, and deliver their results to you; top-level threads do not. Use `t3_thread_send`, `t3_thread_wait`, `t3_thread_read`, `t3_thread_list`, and `t3_thread_interrupt` only on child threads you created.
- If the `t3-code` tools are not available in this session, do not fall back to native sub-agents. Tell the user, and continue sequentially yourself unless told otherwise.

## Tool map

| Need | Tool |
|---|---|
| See which providers/models can run child tasks | `orchestrator_capabilities` (call once, before the first delegation) |
| Default: a child agent whose result comes back to you | `delegate_task` |
| Check or stop a delegated task | `task_status`, `task_cancel` |
| Send plan corrections / the execution command to a child, wait for its next run | `t3_thread_send`, `t3_thread_wait` (use the `childThreadId` from the `delegate_task` result) |
| Inspect or stop your child threads | `t3_thread_read`, `t3_thread_list`, `t3_thread_interrupt` |

`delegate_task` is the only tool that creates threads.

## Workflow

1. **Decompose.** List the units of work. For each: goal, files/areas it touches, dependencies on other units. Group into waves: wave 1 = everything with no dependencies, wave 2 = what needs wave 1, and so on.
2. **Settle shared contracts first.** If units depend on a common interface (types, schema, API shape, config), define it yourself (or make it its own wave-1 unit) before fanning out, and include the agreed contract in every child's prompt.
3. **Spawn the whole wave at once, in the planning phase.** Issue all `delegate_task` calls for the wave in the same turn with `mode: "async"`, each prompt opening with the planning gate line. Never spawn one independent task, wait for it, then spawn the next.
4. **Keep working.** Take the critical-path unit yourself if there is one, or do light prep (integration scaffolding, checking conflicts). Do not busy-poll `task_status` in a loop.
5. **Collect the plans.** When children finish their planning run, T3 wakes you with their results batched together. If you have nothing left to do and are only waiting, end the turn with a short status line in Russian (what is running), not a final report.
6. **Run the planning gate** (next section): review every plan yourself, make the edits it needs, and only then give the explicit execution command per child.
7. **Collect execution results**, then run the next wave the same way.
8. **Verify and integrate.** Do not take summaries on faith: check the diff, read the child via `t3_thread_read` (`activity` view) where a claim matters, resolve conflicts between units, and run build/tests yourself at the end.
9. **Report** to the user in Russian: how the work was split, what each child did, what is verified, what is still open.

## Planning gate (mandatory for every child)

1. **Planning phase.** The first line of every task prompt is:
   `FIRST invoke the planning skill and stay in its planning phase. Do not edit files or run state-changing commands. Return your plan as the result, then wait for an explicit execution command in this thread.`
   The rest of the prompt (goal, context, scope, done-when) is the input for planning. In this phase the child only writes and revises the plan, for as many rounds as needed; it changes files only after the execution command.
2. **Review every plan yourself, always.** The review is mandatory for each child, even when the plan looks fine and needs no edits; never send the execution command on a plan you have not read. Read the latest version of the plan (see step 5 for where it lives) and compare it with the task prompt, your decomposition, and the shared contract. Check: every file is inside the child's scope and not claimed by another unit, the plan is consistent with the contract, it covers every "Done when" item, the verification commands are concrete and runnable, risks and open questions are handled, and there is no unrequested extra work. Compare the plans of different children with each other too. End the review with a verdict per child: approve, or revise with a list of required changes.
3. **If the verdict is revise, make the edits.** Send them into the same child thread with `t3_thread_send` (`mode: "auto"`): one message per child, listing every required change (never use the word `выполняй` in a correction). Wait with `t3_thread_wait` on that child thread, then read the revised plan and review it again from step 2: a revised plan is a new version and needs its own verdict. Repeat until the verdict is approve. Never approve on the assumption that edits were applied.
4. **Give the explicit execution command** only after an approve verdict on the latest version of that child's plan. The command is the literal word `выполняй`, sent as its own message with nothing else in it, never together with plan edits, never before the plan has come back, and never while a correction is pending for that child. Children are approved independently: an approved child may start executing while others are still revising.
5. **Reading plans and collecting results.** The task's published `summary` is the first plan and does not change on follow-ups. Revised plans and the execution outcome appear in `task_status` (`latestTerminal*`) and in the child's last assistant message via `t3_thread_read`. Always review the latest version, never the first summary. Wait with `t3_thread_wait` on each child thread (parallel calls); do not assume you will be woken automatically for follow-up runs.
6. **User approval.** If the user asked to approve plans themselves, or the work is destructive or high-risk (migrations, deletions, publishing, anything hard to revert), show the user the final plans (in Russian: a summary, with paths and commands unchanged) and wait for their go-ahead before sending the execution command.
7. **Violations.** If a child reports that the `planning` skill is unavailable, or starts editing before approval, stop it with `t3_thread_interrupt`, do not let it proceed, and tell the user.

## Writing the task prompt

A child receives **only** the `task` text (plus optional `role`). It does not see the conversation or your history, so the prompt must stand alone. After the planning gate line, include:

- **Goal**: one or two sentences.
- **Context**: relevant paths, decisions already made, conventions, the shared contract from step 2.
- **Scope**: files/directories it owns and may edit; what it must not touch.
- **Done when**: acceptance criteria and the exact commands to verify (tests, typecheck, lint).
- **Return**: planning phase, the plan (steps, files to touch, verification commands, risks, open questions); execution phase, a concise summary (what changed, files touched, verification result, open issues). Write in English.
- **Constraints**: no commits/pushes unless asked; no further delegation unless the prompt says so.

Set `title` (short, specific) and `role` (`implementation`, `research`, `review`, `design`, `test`, `general`). Give every unit its own `clientRequestId`, stable across retries of that same unit.

```
FIRST invoke the planning skill and stay in its planning phase. Do not edit files
or run state-changing commands. Return your plan as the result, then wait for an
explicit execution command in this thread.

Goal: ...
Context: ...
Scope: you own <paths>. Do not edit anything else.
Done when: ...; verify with `<command>`.
Return: plan now; after approval, summary of changes, files touched, test results, open issues.
Constraints: no commits; no further delegation.
```

## What to parallelize

Good fits: independent modules or packages, per-directory bulk edits, research across several areas, tests for separate units, several reviewers or approaches on the same problem (different models give independent opinions), independent test/lint/typecheck runs.

Do not split: tiny tasks (spawn overhead exceeds the work), strictly sequential chains, units that must edit the same files, work whose context cannot be put into a prompt.

## Conflicts and isolation

- Unless a tool result says otherwise, assume children share your working tree. Give each child exclusive ownership of its files; never let two children write the same file. Catch overlaps at the plan review, before any execution starts.
- `delegate_task` has no worktree or workspace option, so isolation comes from planning, not from separate checkouts. If units would overlap on files, put them in different waves (the later one builds on the earlier result) or merge them into one unit. If the work truly needs separate worktrees, tell the user instead of creating top-level threads.
- Keep a wave to roughly 5–8 children unless the user asks for more (provider quotas).

## Providers, models, permissions

- By default children inherit your provider, model, and modes. That is fine for most work.
- Override `target` (`providerInstanceId` / `driverKind` / `model`) deliberately, and only after `orchestrator_capabilities`: a different model for an independent review, a faster one for mechanical edits, a stronger one for hard design.
- Leave `interactionMode` at `inherit`: the `planning` skill, not T3's plan mode, controls the phases.
- A child's `runtimeMode` can never be broader than yours. Do not try.

## Failures and follow-ups

- `failed` / `interrupted`: read the child with `t3_thread_read`, fix the cause (usually missing context in the prompt), and retry as a new `delegate_task` with a new `clientRequestId`. The retried child also starts with planning; paste the earlier approved plan into its prompt so it can finalize quickly. Do not retry an unchanged prompt more than once. Reusing a `clientRequestId` returns the same work, so reuse it only after a lost response.
- Obsolete or stuck child: `task_cancel`. A later active run in the child: `t3_thread_interrupt`.
- Review rounds: each round is a new `delegate_task` containing the original brief plus prior findings, responses, and open objections. Do not reopen a finished review child with `t3_thread_send`. The plan-correction and execution messages of the planning gate are the exception, because the phase state lives in that child thread.
- Typed errors: `parent_not_active` (delegate only during an active run), `provider_unavailable` / `model_unavailable` (re-check capabilities), `runtime_mode_escalation_denied` (narrow the modes), `thread_not_sendable` (check the child's state with `t3_thread_read`).

## Anti-patterns

- Using any provider's native sub-agent tool.
- Creating top-level threads (`create_threads`, `t3_thread_launch`), or messaging threads you did not create.
- Spawning independent tasks sequentially.
- Letting a child skip planning, or execute before its plan is final.
- Sending the execution command in the same message as plan edits.
- Sending `выполняй` on a plan you have not reviewed, or on a revised plan you have not re-reviewed, even if it looks fine.
- One-line prompts that assume the child knows the conversation.
- Two children editing the same file.
- Delegating something that is faster to do yourself.
- Declaring the job done before the children's execution results have arrived.
- Nested delegation chains without a clear need.
- Writing to the user in English, or prompting children in Russian (the word `выполняй` excepted).
- Using the word `выполняй` in any message other than the execution command.
