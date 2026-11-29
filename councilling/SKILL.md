---
name: councilling
description: Runs only on explicit invocation of this skill. Bring in a council of three delegates to review or advise on the user's request.
disable-model-invocation: true
---

# Councilling

Before an audit, address outstanding comments, fix known issues, and run
relevant checks. Give council the updated implementation; do not defer known
fixes until reviews return. If the user wants to discard the implementation
and explore new ideas, skip fixes to code being replaced.

Bring in three delegates to help with the user's request, usually for review
or feedback. Name them `councillor1`, `councillor2`, and `councillor3`.
All three run on the same provider, model, and reasoning effort as this
parent thread: do not override `target` in any delegate call — children
inherit your model by default, and that is the requirement.

In T3 Code, call `orchestrator_capabilities` once before the first
delegation, then start one `delegate_task` per councillor in parallel in the
same turn. Delegation goes through T3 child threads only — never use
provider-native sub-agent tools (Claude Task/Agent, Codex spawn_agent,
OpenCode subagent tools, or similar). If the T3 tools are unavailable,
report that to the user and continue sequentially yourself unless told
otherwise.

Keep the councillors' work read-only: they analyze code and report findings,
they never edit files. Give each delegate the request and relevant context;
the prompt must stand alone. Collect their responses and summarize the
useful findings, disagreements, and recommended next steps.

Do not wait idle. When a result arrives, check its findings against the code
at once and decide what to fix while the other councillors run. Do not edit
files while a councillor still reviews the same checkout. If the user's
instructions mark a councillor as non-blocking, do not wait for it; treat a
late result as feedback and do not record its score.

For a code review, ask each councillor for a score out of 10.
Count each full review pass as one round.
A fresh review after fixes is a new round: start it as new `delegate_task`
calls (one per councillor) containing the original brief plus prior findings
and the fixes made — never reopen a finished review child with
`t3_thread_send`.

If you agree with their recommendations, make the changes and request a
fresh review round after. Continue until all councillors are satisfied with
the outcome.

Do not let repeated reviews result in scope creep. It is your job to fight
to keep scope limited.

## Language

- You work in English: reasoning, delegate prompts, and tool calls.
- Everything addressed to the user is in Russian: status lines, findings
  summaries, questions, and the final report. Keep code, file paths,
  identifiers, commands, scores, and tool names untranslated.

## Results

There is no pull request in this workflow. Put the results in the final
reply to the user, in Russian, with this section (the table stays
untranslated):

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| councillor1 | 7/10 | 9/10 |
| councillor2 | 8/10 | 10/10 |
| councillor3 | 7/10 | 9/10 |
```

If a councillor gives no score, write `no score`. Do not invent one.
