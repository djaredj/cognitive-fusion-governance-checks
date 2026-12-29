---
name: human-in-the-loop-reality-check
description: "Free 5-question Green/Amber/Red self-check from Cognitive Fusion: Three numbers that show whether your human reviewer counts Use when the user asks about whether human review of automated or AI decisions is meaningful, CCPA ADMT or Colorado SB 26-189 human review, or hiring, lending, housing or insurance decisions made with AI. Runs the check with the user and writes a short findings report."
license: "CC BY-NC-ND 4.0 (see LICENSE in the repository)"
---

# Human-in-the-Loop Reality Check

*Three numbers that show whether your human reviewer counts*

Many companies keep a person in the loop so that an AI tool only assists hiring, lending, housing or insurance decisions. From January 1, 2027, California and Colorado rules make that person matter more. California's rules describe human involvement as a reviewer who can interpret the output, weigh it with other information, and has authority to change the decision.

A reviewer approving several hundred recommendations an hour may not meet that description. Three numbers from your workflow logs tell you.

**Why it matters.** California's CCPA ADMT requirements apply from Jan 1, 2027, and they define human involvement by what the reviewer can do: interpret and use the output, consider it with other relevant information, and make or change the decision. Colorado SB 26-189 takes effect the same day and adds a 30-day plain-language explanation after an adverse outcome.

_Sources: Bloomberg Law (2026) on the CCPA ADMT regulations; Mayer Brown, Holland & Knight and DLA Piper (May 2026) on Colorado SB 26-189._

## How to run this check

1. Tell the user what the check covers and that it takes about 15 minutes.
2. Ask the questions below one at a time. For each, read the guidance, ask the user to answer, and score it Green, Amber or Red using the scoring line. Where you have tools that can look the answer up for the user, offer to; never change anything in their systems.
3. If the user is unsure, score it Amber and note what they would need to find out.
4. When all questions are answered, write the report described under **Report**.

## Questions

### 1. Decisions per reviewer per hour

Pull 30 days of logs for one decision type. Divide decisions approved by the reviewer hours spent on them. Compare it with how long it takes to open and read one record properly.

**Scoring:** Green: the rate allows a real look at each record. Amber: you don't know the rate. Red: the rate is faster than a person can open the inputs.

### 2. How often the reviewer changes the recommendation

Count the decisions where the final outcome differs from the AI recommendation. A rate near zero over hundreds of decisions can mean the tool is excellent, or that nobody is really reviewing. You need to know which.

**Scoring:** Green: known, and explained with examples. Amber: known, not explained. Red: not measured.

### 3. Time from recommendation to decision

Median seconds between the recommendation appearing and the decision being recorded. Very short times on complex files are a signal to sample.

**Scoring:** Green: measured and sampled. Amber: measured only. Red: not measured.

### 4. Can the reviewer see what the tool saw?

A reviewer who only sees a score can't analyze "other relevant information." Check whether the screen shows the inputs and reasons.

**Scoring:** Green: inputs and reasons shown. Amber: on request. Red: score only.

### 5. Does the reviewer have authority to change the outcome?

Written authority, and a workflow that lets them do it without escalation or penalty for slowing the queue.

**Scoring:** Green: written and used. Amber: written, rarely used. Red: not written.

## Reading the result

Two or more Reds means the human in the loop may not count as human involvement under the California definition. That can change which duties apply to the decision. Take the numbers to counsel before January 1. Ambers: measure for 30 days and sample 20 decisions. All Green: keep the logs; they are your evidence.

## Report

Give the user:
- a table of the questions with their Green / Amber / Red score and a one-line note each;
- the overall reading from the section above;
- up to three things to do first, starting with any Red.

## More

More free checks: https://cognitivefusion.systems/kits/ · Questions: djj@cognitivefusion.systems

---

_General information, not legal advice. California and Colorado rules are being implemented now; check the current regulation text and any Colorado Attorney General rules with counsel. Independent; not affiliated with or endorsed by the CPPA or the Colorado Attorney General._

_Cognitive Fusion™ · CognitiveFusion Systems LC_
