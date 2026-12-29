---
name: nine-second-gate-check
description: "Free 10-question Green/Amber/Red self-check from Cognitive Fusion: Can one AI agent delete production and the backups? Use when the user asks about whether an AI agent or automation can take destructive or irreversible actions, delete production data or backups, or needs an approval gate. Runs the check with the user and writes a short findings report."
license: "CC BY-NC-ND 4.0 (see LICENSE in the repository)"
---

# The 9-Second Gate Check

*Can one AI agent delete production and the backups?*

AI coding agents and automation tools now run commands, call cloud APIs and change infrastructure. When one of them can reach a destructive action with a broad credential, and the backups sit behind the same credential, the distance between a routine task and a total loss can be one API call.

Ten questions for your CTO or platform lead. Answer for production systems that hold customer or financial data.

**Why it matters.** In April 2026, an AI coding agent fixing a staging problem deleted PocketOS's production database and its backups in a single API call; the founder said it took nine seconds. Reporting pointed to a broad token the agent could reach, backups in the same volume, and no confirmation step.

_Sources: founder's public post as reported by Tom's Hardware, TechSpot and TechRadar (Apr–May 2026). Reported incident._

## How to run this check

1. Tell the user what the check covers and that it takes about 15 minutes.
2. Ask the questions below one at a time. For each, read the guidance, ask the user to answer, and score it Green, Amber or Red using the scoring line. Where you have tools that can look the answer up for the user, offer to; never change anything in their systems.
3. If the user is unsure, score it Amber and note what they would need to find out.
4. When all questions are answered, write the report described under **Report**.

## Questions

### 1. Can any one credential delete production and the backups?

Look for tokens and keys that can both delete the live data store and delete or expire its backups or snapshots.

**Scoring:** Green: no such credential. Amber: one exists, held only by people. Red: an agent or automation could use it.

### 2. Can your AI coding tools reach production credentials at all?

Check environment files, CLI login sessions, config folders and secrets the agent's workspace can read.

**Scoring:** Green: no production credentials reachable. Amber: unsure. Red: yes.

### 3. Are production and non-production separated?

Separate accounts or projects, separate credentials, and a staging token that can't touch production.

**Scoring:** Green: fully separate. Amber: partly. Red: shared.

### 4. Do you have a list of destructive actions?

Deleting databases, volumes, buckets or backups; dropping tables; infrastructure destroy; force-push; bulk deletes; mass messages; payments.

**Scoring:** Green: listed, with owners. Amber: informal. Red: no list.

### 5. Does each destructive action need approval tied to the exact action?

The approver sees the exact command, target and environment, not a general "allow tools" setting.

**Scoring:** Green: yes for all. Amber: some. Red: none.

### 6. Is approval re-checked at the moment of execution?

If the target or command changes after approval, the approval should no longer count.

**Scoring:** Green: yes. Amber: partly. Red: no.

### 7. Are backups isolated from the credentials that can delete production?

A separate account, immutable or locked backups, or copies the production credential can't delete.

**Scoring:** Green: isolated and immutable. Amber: separate but deletable. Red: same place, same credential.

### 8. Have you restored from backup in the last 90 days?

A backup you haven't restored from is a hope, not a control.

**Scoring:** Green: tested, timed and logged. Amber: tested over 90 days ago. Red: never.

### 9. Is a code freeze enforced by tooling, not by instructions?

If a freeze relies on telling the agent not to change anything, it can still change things. Enforce it in permissions or pipelines.

**Scoring:** Green: enforced by permissions. Amber: by process. Red: by instruction only.

### 10. Can you tell agent actions from human actions in your logs?

Separate identities or tags for agents so you can reconstruct what happened.

**Scoring:** Green: yes. Amber: partly. Red: no.

## Reading the result

A Red on question 1, 2 or 7 means one bad command could take the data and the backups together. Fix those before anything else; the kit's credential split procedure takes about a day. Three or more Ambers: run the tabletop exercise this month. All Green: re-run this check whenever you add an agent or a new cloud provider.

## Report

Give the user:
- a table of the questions with their Green / Amber / Red score and a one-line note each;
- the overall reading from the section above;
- up to three things to do first, starting with any Red.

## More

More free checks: https://cognitivefusion.systems/kits/ · Questions: djj@cognitivefusion.systems

---

_General information, not security-engineering advice. Test every change in a non-production environment first. Disclosure: Dee Jared Johnson uses Claude and is a Claude Partner Network member. Independent; not endorsed by Anthropic, Cursor, Railway, Replit or any vendor named._

_Cognitive Fusion™ · CognitiveFusion Systems LC_
