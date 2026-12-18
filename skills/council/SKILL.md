---
name: council
description: "Review a change or a plan with a council of Claude and ChatGPT models. Each one reviews alone, you check each finding and fix the real ones, and the rounds repeat until they are satisfied. Use for /council, or /council N to ask for a score of N out of 10 from each."
argument-hint: "What to review, and an optional target score"
disable-model-invocation: true
---

# Council

Adapted from t3dotgg/tstack council (MIT, Theo Browne). See LICENSE.

Different models find different real bugs. Ask three of them the same question, and let none see the answers of the others.

## The seats

| Seat | In Claude Code | In Codex |
| --- | --- | --- |
| Claude Opus | A subagent with `model: "opus"` | `claude -p --model claude-opus-5-5 --effort high --permission-mode plan "<brief>"` |
| GPT-6.3-Astra | `codex exec -s read-only -C <repo> -m gpt-6.3-astra -c model_reasoning_effort=high "<brief>"` | The same command |
| GPT-6.2-Sol | `codex exec -s read-only -C <repo> -m gpt-6.2-sol -c model_reasoning_effort=high "<brief>"` | The same command |

Use only Claude and ChatGPT models. When I name other models from these two families, use those. When a model is not available, use the strongest one from the same family that is, and tell me.

When I invoke this skill, I approve these handoffs. The repo content that the models read goes to Anthropic and OpenAI. Put no secrets or customer data in the brief.

When a seat fails to start, tell me which one and why. Do not answer in its place.

## 1. Get ready

1. Find the scope: the base commit and the diff, or the plan file. Keep changes that do not belong to this work out of it.
2. Fix the problems that you already know, also from open PR comments, and run the checks. Do not fix code that this work replaces.
3. Write down the diff size with `git diff --shortstat <base>`.

## 2. Send the brief

Send the same brief to all seats at the same time:

```text
Review only. Do not edit, commit, push, comment, or start subagents.
Repo: <absolute path>
Base: <sha>. Read `git diff <base>`, and the untracked files in `git status --short`.
Goal: <one or two sentences>
Out of scope: <scope>
Checks: <results, with checks that are missing or failed before>

Read the code around the change. Find real bugs, broken callers, and places that miss the goal.
Skip style, unless it hides a bug. Prefer the smallest fix.
Flag code, guards, and tests that have little value, and say what to delete.
Ask for a test only when you name the likely regression and why the current checks miss it.
Do not lower the score for a missing test on a narrow fix or a visual change that has proof.

Reply in this format:
SCORE: <n>/10
<id> [blocker|should|nit] <file>:<line> <problem>. Fix: <smallest fix>
```

For a plan, replace the Base and Checks lines with the path of the plan, and ask for wrong assumptions and missing steps in place of bugs.

## 3. Run the rounds

1. Check each finding against the code when it arrives. Do not edit a file until every seat finishes, because an edit changes the code that the others read.
2. Sort the findings. Fix the real ones with the smallest change. Decline the others with evidence, such as a `file:line` or a test result. Two seats that agree are a reason to look harder, not proof.
3. Run the checks again. Then start the next round with fresh runs. Add to the brief what you fixed, what you declined, and the evidence.
4. Stop when every seat reaches the target score, or has no open blocker or should finding when I gave no target.
5. Stop after 3 rounds, unless I set another limit. The limit is not an approval. Show me both sides of each open finding.

Do not add tests or helpers only to raise a score. When the fixes make the diff much larger, stop and ask me.

Do not commit or push. The approval gates in `~/.agents/AGENTS.md` still apply.

## Report

Give the report in the chat only. Do not put the scores or the model names in a commit, a PR body, or a PR comment. Show:

- one score for each seat in each round. Write "no score" when a seat gave none. Never invent a score.
- what you fixed, and which seat found it
- what you declined, and why
- the diff size before and after
- what is still open
