---
name: catch-up
description: "Catch me up on this chat the way a good colleague does: what the work is, where it stands, what changed, and my move. Also checks if the work is still needed. Use for /catch-up."
disable-model-invocation: true
---

# Catch up

Adapted from cursor/plugins pstack ketchup (MIT, Lauren Tan) and t3dotgg/tstack catch-up (MIT, Theo Browne). See LICENSE.

I lost the thread. Get me back into it with as little effort from me as possible, and give me all that I need to move the work forward. I call this after some hours in a running chat, or after days in an old one.

Keep this turn read-only. A `git fetch` is the one exception. Do not change code, start an app or a job, rebase, push, close, comment, or post.

## 1. Gather

- Collect what happened since the last message that I wrote before `/catch-up`: your own work, the reports from subagents, and messages from anyone else. Notifications and subagent results are not my messages.
- Read the current state of each PR, CI run, and agent that this chat touched. Do not trust the state that the chat remembers.
- Find each call that waits on me, also one from before my last message. A call is a choice, an approval, a step that cannot be undone, or access that you do not have. Work that you can do yourself is not a call. Never make up a call to fill the reply.
- Check each number that you will show against its source. Say so when you correct one.

## 2. Check if the work is still needed

Do this when the chat has an open PR, branch, or issue of its own. Fetch, then look at GitHub and the main branch:

- Did our PR merge or close?
- Does the problem still exist on main, or did something fix, remove, or replace it?
- Is another PR or session further along with the same work?
- Did the code under our change move, so that our change no longer fits?
- Is it still worth my time?

Pick one result for each piece of work:

- **Continue.** It is still needed. Also pick this when the choice is close.
- **Update first.** The goal holds, but main moved under it. My move is then to call the `modernize` skill, or to approve a rebase when that skill is not available. If the change needs a rewrite, name the smallest one.
- **Drop.** The evidence is clear that nobody needs it now.

## 3. Write the reply

Four parts, in this order. Follow the active output style. If it bans markdown in chat, write plain lines.

1. **The thread.** One or two sentences: what this work is, why it matters, and where it stands.
2. **Where it stands.** One picture of the path: what is done, where we are now, and what comes next. Skip the picture when one sentence says it all.
3. **What changed.** One line for each thing that I asked for: what came of it, and if it is done, still running, failed, or not checked. Name each bug that you fixed on the way. Give the result of the check in step 2 in one line. Put in screenshots of visible changes. If a visible change has none, write "No screenshot yet" and say what changed on screen.
4. **My move.** Each call that waits on me, the most important first.

If nothing changed and nothing waits on me, say so after the thread and stop.

Give each call these facts, so that I can decide from the reply alone:

- the call itself, with your pick
- what it changes for users
- the evidence for your pick
- the risk, also when it is low
- the link of the PR, issue, or agent, when you have one

For a call between options, say what each option gets me and what it costs. When many items share one call, write the call and your pick once. Then give each item its own line, the riskiest first. Never cut an item or give a count in place of the list. Write "unknown" for a fact that the call needs and you do not have. Never mark something done that still waits on me.

After the calls, name in one line any work left that you can do yourself.

## How it must read

Write like a colleague who sits down next to me and catches me up.

- Use short spoken sentences, and put the point first. Say "Search was slow because an index was missing", not "Search review: done".
- Say what changed for me, not how you did it. Say "the tests pass", not "CI is green".
- Make each line stand alone, so that I can read any one of them first.
- Call each PR, branch, and agent by a name that I know, not by a label that you made up.
- Leave out hashes, paths, commands, and test counts, unless I need one to act.
- If a fact needs context, give the context or leave the fact out.
- Give each fact once, in words or in the picture. Leave out work that changed nothing for me. I ask when I want more.

Keep the first three parts under 100 words together. The calls can take more, because the reply grows with the number of calls.

## Pictures

A picture is a drawing from a visual tool such as `show_widget`, a chart, a Mermaid diagram where the surface renders it, a screenshot, or an Artifact page. A table is not a picture.

Use at most six boxes, with at most eight plain words in each. Draw only facts that you have. Never draw a screen that you did not capture. Do not draw a list of calls. Draw a second picture only when a change or a choice is easier to see than to read, such as a before and after.

## After I approve a drop

Do only the parts that I approved:

1. Close our own PRs and the issues that we opened, each with a reason of one line. When another open PR replaces ours, leave the shared issue open for that PR to close.
2. Never merge or close a PR of another person. Show me the text of a comment before you post it.
3. Stop the servers, tasks, and temporary databases that this chat started. Find each one by its recorded ID or name, never by port or by a name pattern.
4. Leave shared data and uncommitted files as they are, and list them. Remove a worktree or a branch only when I approved that too.
5. Reply with one line for each thing that you closed, stopped, or left. If a step failed, say so, and do not call the work dropped.
