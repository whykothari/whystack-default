---
name: modernize
description: "Bring an old PR (pull request) or branch up to date with its base. First decide if it still belongs: modernize, rework, or close. Use for /modernize, or when I ask to rebase or update an old PR."
disable-model-invocation: true
---

# Modernize

Adapted from t3dotgg/tstack modernize (MIT, Theo Browne). See LICENSE.

Modernize the idea, not only the branch. A clean rebase does not prove that the PR still belongs.

## What you can do without a question

My call of this skill approves a fetch, a temporary worktree, and a rebase inside it. It does not approve a push. Ask me once before the force push, unless I already said to push. Never merge, close, retarget, or comment on a PR unless I ask for it.

## 1. Find what moved

1. Fetch the base branch and the PR head. Write down the SHA of the PR head. The push needs it.
2. Read the goal of the PR, its reviews, and its full diff. For a branch with no PR, read its commits and its issue.
3. Read what landed on the base since the branch left it: `git log <merge-base>..<base>`. Look at the merged PRs and at the open sibling PRs.

Then answer these questions. Cite a commit, a PR, or a `file:line` for each "yes".

- Did something else already solve the problem, or replace it?
- Did an API, a type, a schema, or the owner of this code change?
- Did someone delete, move, or simplify the code that the PR touches?
- Would a merge bring back old behavior, or make two ways to do one thing?

## 2. Pick one result

- **Modernize.** The goal and the shape still fit. Go to section 3.
- **Rework.** The goal still holds, but a rebase keeps the wrong design. Describe the smallest rewrite and stop, unless I asked for the rework.
- **Close.** The work is replaced, out of date, or not worth its cost. Show the evidence and stop. Do not rebase it.

## 3. Rebase and prove it

1. Make a temporary worktree at the PR head: `git worktree add --detach <path> <head-sha>`. My checkout and the PR branch stay as they are until the push.
2. Rebase onto the fetched base. In each conflict, keep the goal of the PR and the newer rules of the base. When a conflict shows that the design no longer fits, abort the rebase and pick again in section 2.
3. Compare the old and new commits with `git range-diff <base> <head-sha> HEAD`. Read the final diff. Explain each difference that the conflicts do not explain.
4. Run the checks for the code that the PR touches.
5. When I approve the push, use the SHA from section 1, so that the push fails if the branch moved: `git push --force-with-lease=<branch>:<head-sha> <remote> HEAD:<branch>`. If it fails, start again from section 1. Never use a plain `--force`.
6. Remove the temporary worktree after the push, or after I say no.

The push changes the PR head. Before you call the PR ready, use the `pr` skill to check its body and its proof images.

## Report

Start with Modernize, Rework, or Close, and the reason. Then give:

- the PR link
- what changed on the base that matters to this PR
- the state of the rebase and the push, and the result of each check
- what I must decide, and what you did not verify
