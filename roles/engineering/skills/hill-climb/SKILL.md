---
name: hill-climb
description: "Run a fix-and-score loop toward a target on your own: set the target, the judges, and a round budget once, then fix, score, and keep only real gains until the target is met or the scores stop improving. Use for /hill-climb, a UI polish loop, or when I say \"keep climbing\" or \"get all to 9\"."
disable-model-invocation: true
---

# Hill climb

A hill climb repeats one loop: change the work, score it, and keep the change only when the score really goes up. I set the goal once. Then you run the loop alone and report once at the end.

Why this skill exists: one UI climb ran about 78 rounds toward 9.8 and stayed at 8.9 to 9.1. Judge scores moved more between two runs than one round of fixes moved them. I typed "keep climbing" about 12 times, and each round stopped to ask "fix them?" and "score them?".

## 1. Set it up once

Ask me these in one round, with your pick for each. Then do not ask again.

- The target: which items, and which score, such as "each screen at 9 or higher".
- The judges: one model from each company, such as Fable and Sol. Give each judge the same rubric.
- The benchmark: real apps to compare with, when the score is relative.
- The round budget: the most rounds to run. Pick 10 if I give no number.
- What I must approve on the way. Everything else, you do alone.

Write the setup at the top of the decision log, with the `show-me-your-work` skill.

## 2. Check before each round

A round that fails on the machine wastes a whole round of judge time.

- Free disk space: run `df -h .`. Below 5 GB, delete build output that this loop made, then check again.
- The browser pane or app window is open and visible, when the judges need screenshots.
- The data is real. Never score a screen or flow that runs against fake jobs or stand-in data. Fix the data first, or stop and tell me.

## 3. Run a round

1. Fix. Take the lowest score with the clearest finding. Make one focused change for each finding.
2. Score. Run each judge 3 times on the new version. Use the median of the 3 scores.
3. Keep or drop. Keep the change only when the median beats the best so far by more than the noise. The noise is the spread of the 3 scores. Drop a change that does not beat it.
4. Log one row: the change, the 3 scores for each judge, and kept or dropped.

Reuse the same judge thread in each round. Send the judge only the new version and the change since its last score. A new thread loses the reasons for earlier scores.

## 4. Stop

Stop at the first of these:

- Every item meets the target.
- 3 rounds in a row give no kept change. This is a plateau.
- The round budget is used up.
- A fix needs a decision that only I can make, such as a brand choice or a new dependency.

Do not stop to ask between rounds. "Fix them?" and "score them?" are part of the loop that I already approved.

## 5. Report once

Show one chart: the best score of each item for each round, with the target as a line. Under it, give at most three lines:

- Where it stopped, and why.
- The score of each item now, against the target.
- What blocks a higher score: a decision for me, or a limit of the judges.

Put screenshots of the final version next to the first version.
