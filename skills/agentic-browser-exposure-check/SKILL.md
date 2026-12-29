---
name: agentic-browser-exposure-check
description: "Free 8-question Green/Amber/Red self-check from Cognitive Fusion: Can a browser act inside your logged-in apps without anyone deciding it should? Use when the user asks about AI browsers, AI sidebars and agent modes in Chrome or Edge, AI browser extensions or desktop AI apps that browse, and whether to allow, scope or block them. Runs the check with the user and writes a short findings report."
license: "CC BY-NC-ND 4.0 (see LICENSE in the repository)"
---

# The Agentic Browser Exposure Check

*Can a browser act inside your logged-in apps without anyone deciding it should?*

AI in the browser now lives in four places: standalone AI browsers, the AI sidebars and agent modes built into mainstream browsers, AI browser extensions, and desktop AI apps with their own browser. Many read what is on the screen and some act: they fill forms, click through flows and complete tasks inside sessions where your staff are already signed in. Most companies haven't decided anything, which means users decided for them.

Eight questions for your security or IT lead.

**Why it matters.** Gartner told CISOs in December 2025 to block AI browsers until enterprise-ready versions are available, citing data sent to cloud back ends and prompt-injected agent actions. The products have moved since: OpenAI retired its standalone ChatGPT Atlas browser on August 9, 2026 and moved its browser agent into the ChatGPT desktop app and a Chrome extension, so the exposure now sits in tools staff already use. A leftover Atlas install no longer receives security updates.

_Sources: Gartner, "Cybersecurity Must Block AI Browsers for Now" (Dec 1, 2025); OpenAI Help Center and The Register (Jul 10, 2026) on the Atlas retirement._

## How to run this check

1. Tell the user what the check covers and that it takes about 15 minutes.
2. Ask the questions below one at a time. For each, read the guidance, ask the user to answer, and score it Green, Amber or Red using the scoring line. Where you have tools that can look the answer up for the user, offer to; never change anything in their systems.
3. If the user is unsure, score it Amber and note what they would need to find out.
4. When all questions are answered, write the report described under **Report**.

## Questions

### 1. Do you know where AI can read or act in browsers on company devices?

Check endpoint inventory for AI-first browsers (including retired ones still installed), AI extensions in mainstream browsers, and desktop AI apps with an in-app browser.

**Scoring:** Green: inventory current. Amber: partial. Red: unknown.

### 2. Are AI sidebars in your standard browser configured by policy?

Mainstream browsers now ship assistants. Managed policies can turn them off, limit them or keep them on with data controls.

**Scoring:** Green: set by policy. Amber: defaults. Red: not reviewed.

### 3. Can an AI browser act inside apps where users are signed in with SSO?

Email, CRM, finance, HR and admin consoles are the high-value targets for an agent that follows instructions hidden on a web page.

**Scoring:** Green: blocked or tested. Amber: unknown. Red: yes, unreviewed.

### 4. Is there a written decision for each AI browser, extension and app: block, pilot or allow?

A decision with an owner and a review date, not an absence of one.

**Scoring:** Green: written, owned. Amber: verbal. Red: none.

### 5. Can users install browsers or extensions without admin approval?

If they can, any block is advisory.

**Scoring:** Green: no. Amber: on some devices. Red: yes.

### 6. Do your proxy, DLP or CASB tools see AI browser traffic?

Page content and history sent to an AI back end may bypass the controls that watch normal uploads.

**Scoring:** Green: yes, tested. Amber: partly. Red: no.

### 7. Do pilot users have settings and rules written down?

Which sites are off-limits, which settings must stay on, what to report.

**Scoring:** Green: yes. Amber: informal. Red: no pilot rules, or no pilot.

### 8. Could an agent complete a mandatory task for a user?

Gartner flags agents completing required training or approvals on someone's behalf. Check training, attestations and approvals.

**Scoring:** Green: controls in place. Amber: unreviewed. Red: possible today.

## Reading the result

A Red on question 3 or 5 means an agent could act in your systems today, and a block may not hold. Fix device control first. Three or more Ambers: write the block-pilot-allow decision this month and give it an owner.

## Report

Give the user:
- a table of the questions with their Green / Amber / Red score and a one-line note each;
- the overall reading from the section above;
- up to three things to do first, starting with any Red.

## More

More free checks: https://cognitivefusion.systems/kits/ · Questions: djj@cognitivefusion.systems

---

_General information, not security-engineering or legal advice. Test browser policies on a pilot group before rolling them out. Independent; not affiliated with or endorsed by Gartner, OpenAI, Microsoft, Google, Perplexity or any browser vendor._

_Cognitive Fusion™ · CognitiveFusion Systems LC_
