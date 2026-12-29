---
name: model-sunset-check
description: "Free 8-question Green/Amber/Red self-check from Cognitive Fusion: Which of your production prompts depend on a model with a shutdown date? Use when the user asks about AI model deprecations or retirements, pinned model snapshots, or production prompts that depend on a model with a shutdown date. Runs the check with the user and writes a short findings report."
license: "CC BY-NC-ND 4.0 (see LICENSE in the repository)"
---

# The Model Sunset Check

*Which of your production prompts depend on a model with a shutdown date?*

Business continuity plans cover data centers, networks and suppliers. They rarely cover the AI model behind a production workflow, even though model providers retire models and snapshots on a published schedule. A retirement is an outage you can see coming and still miss.

Eight questions for whoever owns your AI features. Answer for workflows customers or staff rely on every day.

**Why it matters.** OpenAI shut down six API model families, including gpt-5 and o3, on December 11, 2026, after a June 11 notice, and closed self-serve fine-tuning on December 15. Its legacy audio, realtime and transcription models are scheduled to go on January 20, 2027. Its stated minimum notice for generally available API models is 6 months.

_Source: OpenAI API deprecations page and deprecation policy (primary), checked December 29, 2026. Other providers publish similar schedules._

## How to run this check

1. Tell the user what the check covers and that it takes about 15 minutes.
2. Ask the questions below one at a time. For each, read the guidance, ask the user to answer, and score it Green, Amber or Red using the scoring line. Where you have tools that can look the answer up for the user, offer to; never change anything in their systems.
3. If the user is unsure, score it Amber and note what they would need to find out.
4. When all questions are answered, write the report described under **Report**.

## Questions

### 1. Do you have a list of every production prompt or workflow and the exact model behind it?

Exact means the model ID or snapshot, not "we use GPT" or "we use Claude". Include prompts inside low-code tools and SaaS features you configured.

**Scoring:** Green: complete list with model IDs. Amber: partial. Red: no list.

### 2. Does any of them run on a model or snapshot with a published shutdown date?

Check each provider's deprecations page against your list. Include platform features (prompt objects, assistants, eval tools), not just models.

**Scoring:** Green: none within 6 months. Amber: one within 6 months, with a plan. Red: one within 90 days, or you don't know.

### 3. Do you pin snapshots, or call a rolling alias?

A pinned snapshot breaks on its shutdown date. A rolling alias changes underneath you. Both are fine if you know which one you chose and why.

**Scoring:** Green: chosen and documented per workflow. Amber: mixed, undocumented. Red: unknown.

### 4. Who receives provider deprecation notices?

Notices usually go by email to the account owner. If that person left or the address is a shared inbox nobody reads, notices are lost.

**Scoring:** Green: a named owner and a monitored alias. Amber: one person. Red: unknown or a former employee.

### 5. Do you have a regression test set for each critical prompt?

Ten to thirty real inputs with expected outputs, so you can tell whether a new model behaves the same before you switch.

**Scoring:** Green: yes, run on every model change. Amber: some prompts. Red: none.

### 6. Is there a tested fallback model for each critical workflow?

A second model or provider you have actually run the regression set against, with a switch you can flip.

**Scoring:** Green: tested in the last 90 days. Amber: named but untested. Red: none.

### 7. Is the model dependency in your continuity plan?

Who decides to switch, how long it takes, and what customers are told if a model is withdrawn early.

**Scoring:** Green: written and owned. Amber: informal. Red: not covered.

### 8. Do your SaaS vendors tell you when the model inside their feature changes?

AI features in CRM, support, HR and finance tools change models too. Ask whether their contract or release notes say so.

**Scoring:** Green: contract or notice commitment. Amber: release notes only. Red: unknown.

## Reading the result

A Red on question 1 or 2 means you can't yet say whether a shutdown date already affects you; build the list this week. A Red on 4 means notices may already be going to nobody. Three or more Ambers: build regression sets for your top five prompts before the next retirement on your list.

## Report

Give the user:
- a table of the questions with their Green / Amber / Red score and a one-line note each;
- the overall reading from the section above;
- up to three things to do first, starting with any Red.

## More

More free checks: https://cognitivefusion.systems/kits/ · Questions: djj@cognitivefusion.systems

---

_General information, not engineering or legal advice. Vendor dates change: check each provider's deprecation page before you act. Independent; not affiliated with or endorsed by OpenAI, Microsoft, Anthropic, Google or any vendor named._

_Cognitive Fusion™ · CognitiveFusion Systems LC_
