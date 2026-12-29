---
name: orphaned-agent-sweep
description: "Free 5-question Green/Amber/Red self-check from Cognitive Fusion: What still runs under the names of people who left? Use when the user asks about offboarding, leavers, AI agents, automations, API keys or OAuth grants left behind by people who left or changed roles. Runs the check with the user and writes a short findings report."
license: "CC BY-NC-ND 4.0 (see LICENSE in the repository)"
---

# Orphaned Agent Sweep

*What still runs under the names of people who left?*

When someone leaves or changes roles, HR's checklist closes their accounts and IT's review removes their access. Neither usually looks for the automations, AI agents and API keys that person built, which keep running on their credentials or on keys nobody owns.

This takes 15 minutes. Pick three people who left or changed roles in the last 90 days and look in the five places below.

**Why it matters.** In a 2026 survey of 508 US IT and security leaders, 47% said non-human identities such as service accounts, API keys, automation workflows and AI agents outnumber their human users, and only 22% said they had full visibility into them.

_Source: ConductorOne (now C1), Future of Identity Report, March 2026. Vendor survey; cite it as such._

## How to run this check

1. Tell the user what the check covers and that it takes about 15 minutes.
2. Ask the questions below one at a time. For each, read the guidance, ask the user to answer, and score it Green, Amber or Red using the scoring line. Where you have tools that can look the answer up for the user, offer to; never change anything in their systems.
3. If the user is unsure, score it Amber and note what they would need to find out.
4. When all questions are answered, write the report described under **Report**.

## Questions

### 1. Automation flows they owned

Search your automation platforms (for example Power Automate, Zapier, Make, n8n, Workato) for flows owned or created by each person. Note whether each is still running and what it touches.

**Scoring:** Green: none found, or all reassigned. Amber: found, owner unclear. Red: you can't search by owner.

### 2. AI agents and assistants they built or shared

Custom agents and assistants built in office suites and AI platforms, shared workspaces, saved prompts that run on a schedule, and bots in chat tools.

**Scoring:** Green: none, or reassigned. Amber: found, not reassigned. Red: no way to list them.

### 3. API keys and tokens issued to them

Keys in cloud consoles, developer portals and vendor dashboards created by the person. A key keeps working after its creator leaves unless someone revokes it.

**Scoring:** Green: revoked or rotated to a service identity. Amber: found, still active. Red: not checked.

### 4. App consents and connectors they authorized

OAuth grants and connectors in email, ERP and CRM systems that the person approved, letting an app act with their access.

**Scoring:** Green: reviewed. Amber: found, still active. Red: not checked.

### 5. Scheduled jobs and scripts under their name

Scheduled tasks, scripts and bots on servers or in service accounts the person created or ran.

**Scoring:** Green: none, or moved. Amber: found. Red: not checked.

## Reading the result

Any Red means your offboarding can't see agents and automations yet. Any Amber is an agent running without an accountable owner; give it one this week. If you found something for even one of the three people, assume the same is true across every leaver in the last year.

## Report

Give the user:
- a table of the questions with their Green / Amber / Red score and a one-line note each;
- the overall reading from the section above;
- up to three things to do first, starting with any Red.

## More

More free checks: https://cognitivefusion.systems/kits/ · Questions: djj@cognitivefusion.systems

---

_General information, not legal or security-engineering advice. Disclosure: Dee Jared Johnson uses Claude and is a Claude Partner Network member. Independent; not endorsed by Anthropic or any vendor named._

_Cognitive Fusion™ · CognitiveFusion Systems LC_
