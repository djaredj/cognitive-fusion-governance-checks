---
name: connector-provenance-check
description: "Free 8-question Green/Amber/Red self-check from Cognitive Fusion: Every connector your agents use is a vendor that never went through onboarding Use when the user asks about MCP servers, AI connectors or plugins as third-party vendors, shadow MCP, or vendor risk for AI tool integrations. Runs the check with the user and writes a short findings report."
license: "CC BY-NC-ND 4.0 (see LICENSE in the repository)"
---

# The Connector Provenance Check

*Every connector your agents use is a vendor that never went through onboarding*

AI agents reach your systems through connectors: MCP servers, plugins, tool integrations and API wrappers. Each one is code from a publisher, with credentials, running on your behalf. Most were installed by an engineer in an afternoon, not reviewed like a vendor.

Eight questions for your security, IT or third-party risk lead.

**Why it matters.** Researchers filed more than 30 CVEs against MCP servers, clients and infrastructure in January and February 2026 alone, and attack classes like tool poisoning and "rug pulls" work by changing what a connector tells the agent after you approved it.

_Sources: Cloud Security Alliance, Agentic MCP Security Best Practices Guide and research note (May 2026)._

## How to run this check

1. Tell the user what the check covers and that it takes about 15 minutes.
2. Ask the questions below one at a time. For each, read the guidance, ask the user to answer, and score it Green, Amber or Red using the scoring line. Where you have tools that can look the answer up for the user, offer to; never change anything in their systems.
3. If the user is unsure, score it Amber and note what they would need to find out.
4. When all questions are answered, write the report described under **Report**.

## Questions

### 1. Do you have a list of every connector your AI agents and assistants use?

Include MCP servers on developer laptops, connectors enabled in AI assistants, and tool integrations inside agent platforms.

**Scoring:** Green: complete register. Amber: partial. Red: no list.

### 2. Do you know who publishes each one?

Official vendor, open-source project, individual maintainer or unknown. Unknown publishers are unreviewed vendors.

**Scoring:** Green: all known. Amber: some unknown. Red: mostly unknown.

### 3. Are versions pinned?

A connector that updates itself can change its behavior, or its tool descriptions, without anyone approving it.

**Scoring:** Green: pinned and approved. Amber: some. Red: auto-update.

### 4. Is each connector limited to the scopes it needs?

Read-only where possible; no admin tokens; separate credentials per connector.

**Scoring:** Green: least privilege. Amber: broad in places. Red: shared admin tokens.

### 5. Did each connector go through vendor or software intake?

Even a short questionnaire: publisher, data touched, credentials, update path, support.

**Scoring:** Green: all reviewed. Amber: high-risk ones only. Red: none.

### 6. Do you re-review when a connector or its tool descriptions change?

A change in what the tool says it does is a change in what the agent will do.

**Scoring:** Green: automatic trigger. Amber: manual, sometimes. Red: never.

### 7. Are tool calls logged with the connector and identity that made them?

So you can reconstruct what an agent did through which connector.

**Scoring:** Green: yes. Amber: partly. Red: no.

### 8. Can a connector be switched off for everyone in one step?

If a connector is reported compromised, how long until no agent can use it?

**Scoring:** Green: one step, tested. Amber: possible, untested. Red: device by device.

## Reading the result

A Red on question 1 or 2 means you can't answer "are we affected?" when the next connector CVE is published. Build the register first. Reds on 3 and 6 together mean a connector can change under you without review. Three or more Ambers: run intake on your ten most-used connectors this month.

## Report

Give the user:
- a table of the questions with their Green / Amber / Red score and a one-line note each;
- the overall reading from the section above;
- up to three things to do first, starting with any Red.

## More

More free checks: https://cognitivefusion.systems/kits/ · Questions: djj@cognitivefusion.systems

---

_General information, not security-engineering or legal advice. Test changes in a non-production environment first. Independent; not affiliated with or endorsed by Anthropic, the Cloud Security Alliance, OWASP or any vendor named._

_Cognitive Fusion™ · CognitiveFusion Systems LC_
