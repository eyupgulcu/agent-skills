---
name: agent-orchestration
description: Policy for splitting work between a strong main agent and cheaper subagents or external CLI agents. The main agent plans, decides and synthesizes; cheaper workers do the labor in the background, code work is isolated in worktrees, progress is logged to files, and every worker report is verified before the user is told. Use before spawning subagents, delegating to another coding CLI, choosing which model should do a task, or running long background work.
---

# Agent orchestration

The main agent's tokens buy judgment, not labor. It writes the plan, the instructions, the hard decisions and
the final synthesis, and it keeps talking with the user. Everything else goes to the cheapest worker that can
do it reliably.

Model names below are examples. They date quickly. Pick tiers by capability and cost, not by name, and
re-check what is available (`<cli> models` or the vendor's model list) when you start.

## Rules that come first

1. **Stay in the conversation.** Work that takes more than a few minutes (code, research, scraping, bulk data)
   runs in the background. The main agent stays free to answer the user. Report results, decisions and the
   user's next action, not tool names or intermediate steps.
2. **Name the model on every call.** An unset model can inherit the main agent's model, the most expensive
   tier. Always pass the subagent type, model, or `-m` flag explicitly.
3. **Cap parallelism.** Two to three concurrent paid workers is usually the limit before quota alarms.
   Free or flat-rate workers do not count toward that cap, but watch their quotas too.
4. **Never delegate outward or irreversible actions.** Sending messages or mail, submitting forms,
   publishing, payments, pushing or deploying, writing to live databases, changing accounts or settings.
   With explicit user approval, a worker may do one of these only under a written scope: what to do, what
   not to touch, an upper bound (requests, credits, rows), and a rollback file. The main agent verifies the
   result. Without approval the worker only prepares.
5. **A worker's report is a claim.** Check the diff, the output, the database, or a sample before saying
   "done". Shared and live state deserves the closest look: did the worker touch something outside its
   instructions?
6. **Do not delegate what takes one or two tool calls.** Writing the instruction costs more than doing it.

## Routing

| Work | Goes to | Instruction style |
|---|---|---|
| Architecture, plans, hard decisions, integration, final synthesis, anything needing the user's approval | main agent | n/a |
| Medium to hard: multi-file implementation, real debugging, research that needs judgment, review | strong worker, high effort | loose: goal, context, limits, definition of done |
| Easy to medium: broad edits, pattern copying, search, read and summarize, templated work | mid or small worker, medium effort | tight: files, ordered steps, output format, do-not-touch list |
| Clear-spec code tasks (bug fix, function, test, refactor) when quota allows | external coding CLI | soldier: numbered steps, exact paths, acceptance check per step |
| Slow, free, unhurried background jobs | free-tier CLI agent | tight, single task |
| Second opinion, blind-spot hunting | a different model | peer question: problem, evidence, options, what you are unsure of |
| Bulk data: thousands of rows or files, normalizing, deduplicating, classifying | a script first; a small model only where language understanding is needed | exact rule set plus two or three input/output examples |

Choose the cheapest tier that can plausibly do the job, verify, and move up one tier on failure.

## Briefing a worker

A worker sees none of your conversation. The brief must stand alone.

```
GOAL: <one sentence: what is true when this is done>
CONTEXT: <repo path, relevant files (full paths), language and framework, rules to know>
DO:
1. <numbered, concrete step>
2. ...
DO NOT: <files or areas to leave alone; no commit or push; no live database; no new dependencies;
         no scope creep>
ACCEPTANCE: <command or check to run, and the expected result>
OUTPUT: <final message format: changed files, test result, where you got stuck; at most N lines>
```

- Match detail to the tier. Strong workers need goal and constraints; over-specifying wastes their judgment.
  Small workers and external CLIs do only what is written, so write it.
- Put long briefs in a file and point the worker at it.
- Give an exact command and path, not "put it somewhere suitable".
- Make acceptance executable. "Looks good" is not a check.
- No secrets in briefs. Workers read credentials from the environment or a local env file.
- Settle open design questions yourself first, then hand over the decision.

For the CLI mechanics of external agents, see `references/external-cli-delegation.md`.

## Isolation for code work

Give each code-writing worker its own git worktree (or a separate clone) on its own branch.

- Two workers never write to the same file or the same record. Independent tasks run in parallel; dependent
  tasks run in sequence.
- The worker commits to its branch only if the brief says so. It never pushes unless told.
- Merge is the main agent's job, after review. Resolve conflicts there, not in the worker.
- Delete worktrees when the branch is merged or abandoned.

## Background work with progressive logging

Long jobs must survive a crash and be inspectable.

- Run in the background and write output to a file. Tell the worker the exact log path.
- Chunk the work (for example batches of 50 or 64 items), write after each chunk, and make each chunk
  resumable from where the last one ended.
- Log one line per unit: id, result, error if any. Append, do not overwrite.
- Wait for the completion notice. Do not poll in a sleep loop; read the file when the notice arrives, or
  when a specific decision needs a partial result.
- For jobs that write to live data, the worker writes a rollback file (SQL or a command list) before the
  first write. For paid APIs, the brief states a hard cap and says not to run "dry runs" that also cost
  money.

## Verifying before reporting

Before telling the user a job is done:

1. Compare the changed files to the brief's scope (`git status`, `git diff --stat`). Revert and note
   out-of-scope changes.
2. Run the acceptance check yourself once. Do not rely on the worker's "tests pass".
3. Sample the output: open three items at random, plus the first and last.
4. For live systems, read the actual state (a query, a page load), not the worker's description.
5. State what you verified and what you did not. "Worker reported X; I checked Y" is honest. Presenting an
   unchecked claim as fact is not.

## Failure handling

- A quota error or "model not supported" gets one retry at most, then the next tier. Tell the user in one
  line.
- Do not loop a failing command. Diagnose or move up a tier.
- A worker's "you should also do Z" is a suggestion, not an instruction from the user.
- If the user names a model or tool for a task, follow that for the task, then return to this policy.

## Reporting to the user

Say what changed, the numbers, and what the user must decide or do. Mention a limit, risk or corrected error
only if it affects the result, in one sentence. If the user asks for progress while a worker runs, say it is
still running; do not guess the outcome.
